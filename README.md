## Manual técnico — Didacta Vision

**Versão 1.3 · 14/12/2026**
Público: equipe de desenvolvimento e infraestrutura. Manual do usuário é documento separado.

Comandos na ordem de execução, prontos para copiar. Cada passo traz o resultado esperado; se o seu for diferente, vá ao item 8.

## 1. Visão geral

O sistema reúne catálogo de filmes com temática científica, agendamento de sessões e reserva de vagas do projeto "Luz, Ciência e Ação", substituindo a divulgação por WhatsApp, cartazes e planilhas.

Funcionalidades: catálogo com filtro por gênero e tema (RF03), cadastro, login e recuperação de senha por e-mail (RF01, RF02, RF12), reserva e cancelamento de vaga (RF04, RF05), confirmação de presença por professor (RF08), CRUD administrativo de filmes, gêneros, temas, locais e sessões (RF07), fórum e avaliação por filme (RF09–RF11), controle de acesso por perfil (RF13).

Tecnologias: Python 3.12, Django 5.2 (padrão MVT), SQLite como banco padrão com MySQL 8.0 opcional, HTML5/CSS3/JavaScript/AJAX, hash Argon2, Docker Compose, Nginx + Gunicorn, Ubuntu 22.04 em VM Microsoft Azure, Git e GitHub.

Rotas principais: `/` (catálogo), `/films/<id>/` (detalhe, sessões, fórum), `/register/`, `/login/`, `/password-reset/`, `/support/tickets/`, `/admin/`.

## 2. Requisitos

Hardware: 2 vCPU, 4 GB de RAM, 10 GB livres em disco.

| Software | Versão |
|---|---|
| Ubuntu / Debian ou WSL2 | 22.04 |
| Python | 3.12 |
| pip | 24.0 |
| Git | 2.40 |
| Django | 5.2 (via `requirements.txt`) |
| Docker e Docker Compose | 24.0 / v2 (para o fluxo com containers) |
| Banco | SQLite 3 (padrão) |
| MySQL Server | 8.0 (só se `DB_USE_MYSQL=True`) |

```bash
sudo apt update
sudo apt install -y python3-venv python3-dev build-essential \
  libjpeg-dev zlib1g-dev git
```

Esperado: termina em `Setting up ...` sem linha `E:`. Confirme com `python3 --version` → `Python 3.12.x`.

`libjpeg-dev` e `zlib1g-dev` são obrigatórios para o Pillow.

**Somente se for usar MySQL sem Docker**, acrescente:

```bash
sudo apt install -y pkg-config default-libmysqlclient-dev mysql-server
```

`default-libmysqlclient-dev` e `pkg-config` são obrigatórios para o driver `mysqlclient`.

## 3. Instalação

Escolha um caminho: **3.A** (local, recomendado para desenvolvimento) ou **3.B** (Docker). Não faça os dois.

### 3.A Instalação local

Execute como usuário comum, nunca como root. Tempo estimado: 10 min.

**3.A.1 Clonar o repositório**

```bash
git clone <URL_DO_REPOSITORIO> Didacta-Vision
cd Didacta-Vision
```

Esperado: `Cloning into 'Didacta-Vision'...` e o prompt volta no diretório. `ls` deve listar `manage.py`, `requirements.txt`, `config/` e `docs/`.

**3.A.2 Criar e ativar o ambiente virtual**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Esperado: o prompt passa a iniciar com `(.venv)`.

**3.A.3 Instalar dependências**

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Esperado: termina em `Successfully installed Django-5.2 ...`.

**3.A.4 Criar o arquivo de ambiente**

```bash
cp .env.example .env
python -c "from django.core.management.utils import get_random_secret_key as g; print(g())"
```

Esperado: uma linha de ~50 caracteres aleatórios. Cole em `SECRET_KEY`.

Com SQLite, ajuste `SQLITE_DB_PATH` para um caminho local: `SQLITE_DB_PATH=db/db.sqlite3` (o exemplo traz `/app/db/`, que é o caminho dentro do container).

**3.A.5 Aplicar as migrações**

```bash
mkdir -p db
python manage.py migrate
```

Esperado: sequência de `Applying ... OK`, terminando em `Applying sessions.0001_initial... OK`. Confirme com `ls -l db/db.sqlite3`.

**3.A.6 Criar o superusuário**

```bash
python manage.py createsuperuser
```

Informe e-mail, usuário e senha de 8+ caracteres. Esperado: `Superuser created successfully.`

**3.A.7 Subir o servidor**

```bash
python manage.py runserver
```

Esperado: `Starting development server at http://127.0.0.1:8000/`. Abra a home — o catálogo deve carregar — e `/admin/` — a tela de login do Django deve abrir. Encerre com `Ctrl+C`.

**3.A.8 Conferir a instalação**

```bash
python manage.py check
python manage.py test
```

Esperado: `System check identified no issues (0 silenced).` e, ao final dos testes, `OK`.

### 3.B Instalação com Docker

```bash
cp .env.example .env
docker compose up --build
```

Esperado: serviços `web` e `db` iniciados, aplicação em http://127.0.0.1:8080/. O banco fica no volume `/app/db/`, fora da imagem, e `SQLITE_DB_PATH` já aponta para lá.

Para rodar comandos dentro do container:

```bash
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py migrate
```

Encerrar: `docker compose down` (mantém o volume) ou `docker compose down -v` (apaga o banco).

### 3.C Opcional — trocar SQLite por MySQL

```bash
sudo mysql -e "CREATE DATABASE didacta_vision CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
sudo mysql -e "CREATE USER 'didacta'@'localhost' IDENTIFIED BY 'senha-forte';"
sudo mysql -e "GRANT ALL PRIVILEGES ON didacta_vision.* TO 'didacta'@'localhost'; FLUSH PRIVILEGES;"
```

No `.env`, descomente `DB_USE_MYSQL=True` e preencha as variáveis `DB_*`. Fora do Docker, `DB_HOST=127.0.0.1`. Depois, `python manage.py migrate`.

## 4. Configuração

Toda a configuração vem do `.env`, lido por `django-environ`. Nenhuma variável sensível é versionada; o modelo é o `.env.example`.

| Variável | Obrigatória | Efeito |
|---|---|---|
| `SECRET_KEY` | sim | Assina sessão, CSRF e tokens de reset |
| `DEBUG` | sim | `True` em dev, `False` em produção |
| `ALLOWED_HOSTS` | sim | Hosts aceitos, separados por vírgula |
| `CSRF_TRUSTED_ORIGINS` | em produção | Origens confiáveis, com `https://` |
| `SQLITE_DB_PATH` | com SQLite | Caminho do arquivo do banco |
| `DB_USE_MYSQL` | não | `True` ativa MySQL no lugar do SQLite |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | com MySQL | Conexão do banco (`DB_HOST=db` no Compose) |
| `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` | para e-mail | Remetente e senha SMTP (senha de app se houver 2FA) |
| `EMAIL_TIMEOUT` | não | Timeout SMTP em segundos (padrão 10) |
| `EMAIL_MAILGUN_API_KEY`, `EMAIL_MAILGUN_DOMAIN` | não | Envio por HTTPS via Mailgun |
| `EMAIL_MAILGUN_ONLY` | não | `True` força apenas Mailgun |

**`SECRET_KEY`** — gerada em 3.A.4, nunca reaproveitada de outro ambiente, nunca comitada. Trocar a chave invalida sessões e links de recuperação de senha.

**`DEBUG`** — em `True` o Django serve arquivos estáticos e mostra traceback com variáveis. Em produção, obrigatoriamente `False`, com `ALLOWED_HOSTS` contendo o domínio e/ou o IP da VM, senão todo acesso retorna 400.

**Produção:**

```dotenv
DEBUG=False
ALLOWED_HOSTS=didacta-vision.belgiumcentral.cloudapp.azure.com
CSRF_TRUSTED_ORIGINS=https://didacta-vision.belgiumcentral.cloudapp.azure.com
```

**Banco** — `SQLITE_DB_PATH` difere entre local e container: `db/db.sqlite3` fora do Docker, `/app/db/db.sqlite3` dentro. O diretório precisa existir e ser gravável.

**E-mail** — a recuperação de senha envia um código por e-mail. Configure `EMAIL_HOST_USER` e `EMAIL_HOST_PASSWORD`, ou `EMAIL_MAILGUN_API_KEY` + `EMAIL_MAILGUN_DOMAIN` para envio por HTTPS, que atravessa a rede do IFRN. Sem isso, a recuperação não funciona. Detalhamento: seção "Envio de e-mail" do README.

## 5. Arquitetura

O projeto usa um único app Django, `didacta`, dentro do pacote `config/`. A separação é por módulo, não por app:

| Caminho | Responsabilidade |
|---|---|
| `config/settings.py` | configuração, leitura do `.env`, banco, e-mail, `PASSWORD_HASHERS` (Argon2) |
| `config/urls.py` | URLs raiz, incluindo as do app |
| `config/didacta/models.py` | Usuario, Filme, Genero, Tema, Local, Sessao, Reserva, Presenca, Comentario, Avaliacao, Ticket |
| `config/didacta/views.py` | catálogo, detalhe, reserva, fórum, perfil, painel |
| `config/didacta/formularios.py` | formulários e validação, inclusive e-mail duplicado |
| `config/didacta/urls.py` | rotas do app |
| `config/didacta/admin.py` | registro e permissões do Django Admin |
| `config/didacta/autenticacao_backend.py` | autenticação por e-mail ou nome de usuário |
| `config/didacta/email_utils.py` | envio do código de recuperação (SMTP e Mailgun) |
| `config/didacta/templatetags/` | filtros de template |
| `config/didacta/management/` | comandos de manutenção |
| `config/didacta/templates/`, `static/` | apresentação e arquivos de interface |
| `docs/diagramas/`, `docs/prototipos/` | diagramas e protótipos de referência |

**Fluxo de uma reserva:** `urls.py` → view → `@login_required` → checagem de vaga e de duplicidade → `transaction.atomic` grava a `Reserva` e decrementa a vaga → redirect com mensagem de sucesso ou de sessão lotada.

**Camadas:** regra de negócio em `models.py` (`tem_vagas`, `confirmar_presenca`); validação em `formularios.py`; `views.py` orquestra e controla acesso; template só apresenta.

**Convenções:** `ForeignKey` sempre com `on_delete` explícito; branches `feat/`, `fix/<issue>-`, `docs/`; PR com `Closes #<issue>`. Testes ficam ao lado do código, como `test_<assunto>.py`.

## 6. Modelo de dados

Diagrama mantido em `docs/diagramas/`. Entidades e relações:

```mermaid
erDiagram
    USUARIO ||--o{ RESERVA : faz
    USUARIO ||--o{ COMENTARIO : escreve
    USUARIO ||--o{ AVALIACAO : avalia
    USUARIO ||--o{ TICKET : abre
    FILME ||--o{ SESSAO : possui
    FILME ||--o{ COMENTARIO : recebe
    FILME ||--o{ AVALIACAO : recebe
    FILME }o--|| GENERO : classificado
    FILME }o--o{ TEMA : aborda
    LOCAL ||--o{ SESSAO : sedia
    SESSAO ||--o{ RESERVA : contem
    RESERVA ||--|| PRESENCA : gera
```

| Entidade | Campos principais |
|---|---|
| `Usuario` | nome, e-mail único, senha (Argon2), perfil, `is_staff` |
| `Filme` | título, sinopse, duração, classificação, cartaz, trailer, gênero |
| `Genero`, `Tema` | nome único |
| `Local` | nome, endereço, capacidade |
| `Sessao` | filme, local, data/hora, vagas |
| `Reserva` | usuário, sessão, data, status |
| `Presenca` | reserva, confirmada, confirmada por |
| `Comentario`, `Avaliacao` | filme, autor, texto / nota |
| `Ticket` | usuário, assunto, mensagem, status |

Regras: e-mail único; `UniqueConstraint` em usuário + sessão; reserva só com vaga disponível; `on_delete=CASCADE` em dados do usuário.

Migrações em `config/didacta/migrations/`, nunca editadas depois de aplicadas em produção. Antes de migrar em produção, `python manage.py dumpdata > backup.json`.

## 7. Perfis e permissões

| Perfil | Grupo | Acessa | Não acessa |
|---|---|---|---|
| Visitante | — (anônimo) | Home, catálogo, detalhe do filme, cadastro | Reserva, fórum, avaliação, ticket |
| Aluno | `Aluno` | Reserva, cancelamento, histórico, perfil, comentário, avaliação, ticket | Cadastro de sessão, confirmação de presença |
| Professor | `Professor` | Tudo do aluno + confirmação de presença + moderação do fórum | Configurações, exclusão de usuários |
| Administrador | `Administrador` + `is_staff` | CRUD completo, notificações, `/admin/` | — |

Aplicação: `@login_required` em rotas privadas, `@permission_required` por perfil, checagem explícita na view; `{% if user.perfil == ... %}` no template serve só para exibir, nunca como regra.

**Criar os grupos numa instalação nova:**

```bash
python manage.py shell -c "
from django.contrib.auth.models import Group
[Group.objects.get_or_create(name=n) for n in ['Aluno','Professor','Administrador']]
print('grupos criados')
"
```

Esperado: `grupos criados`.

**Promover um usuário a administrador:**

```bash
python manage.py shell -c "
from config.didacta.models import Usuario
u = Usuario.objects.get(email='pessoa@exemplo.com')
u.perfil = 'administrador'; u.is_staff = True; u.save()
print('promovido')
"
```

## 8. Problemas comuns

Erros de instalação e configuração, com a correção direta:

| Erro | Causa | Correção |
|---|---|---|
| `ModuleNotFoundError: No module named 'django'` | venv inativo | `source .venv/bin/activate` |
| `error: command 'gcc' failed` ao instalar Pillow | faltam compilador e headers | `sudo apt install build-essential libjpeg-dev zlib1g-dev` e reinstale |
| `Permission denied` em `.venv` | venv criado com `sudo` | `sudo chown -R $USER:$USER .venv` |
| `error: externally-managed-environment` | pip global em Ubuntu 24.04 | use o venv (3.A.2) |
| `ImproperlyConfigured: SECRET_KEY` | `.env` ausente ou vazio | `cp .env.example .env` e gere a chave |
| `unable to open database file` | diretório do `SQLITE_DB_PATH` inexistente | `mkdir -p db` e ajuste o caminho no `.env` |
| `database is locked` | dois `runserver` simultâneos | feche o duplicado; em carga, use MySQL |
| `no such table` | migrações não aplicadas | `python manage.py migrate` |
| `DisallowedHost` | host fora de `ALLOWED_HOSTS` | acrescente o domínio ou IP ao `.env` |
| `CSRF verification failed` | `CSRF_TRUSTED_ORIGINS` ausente | defina com `https://` + domínio |
| `That port is already in use` | porta 8000 ocupada | `python manage.py runserver 8001` |
| `docker compose` não encontrado | plugin ausente | instale o Docker Compose v2 ou use a instalação local (3.A) |
| `Cannot connect to the Docker daemon` | serviço parado ou sem permissão | `sudo systemctl start docker` e `sudo usermod -aG docker $USER` |
| `mysql_config not found` | falta `default-libmysqlclient-dev` | `sudo apt install default-libmysqlclient-dev pkg-config` e reinstale |
| `Access denied for user 'didacta'` | senha divergente | recrie a senha (3.C) e atualize `DB_PASSWORD` |
| `Can't connect to MySQL server` | serviço parado ou `DB_HOST` errado | `sudo systemctl start mysql`; use `127.0.0.1` fora do Docker |
| E-mail de recuperação não chega | SMTP sem credencial ou bloqueado | configure senha de app ou Mailgun; veja README |
| Cartaz retorna 404 | `media/` sem permissão | `chmod -R 755 media/` |