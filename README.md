# Devlog — Gestão de Chamados Técnicos via QR Code

Sistema web desenvolvido como Trabalho de Conclusão de Curso (TCC) em Sistemas de Informação pela UFVJM, para abertura e gestão de chamados técnicos a partir da leitura de QR Codes.

## Telas do sistema

### Tela inicial

![Tela inicial](docs/images/01-tela-inicial.jpeg)

### Histórico de falhas com filtro por período

![Histórico de falhas](docs/images/02-historico-falhas.jpeg)

### Lista de dispositivos

![Lista de dispositivos](docs/images/03-lista-dispositivos.jpeg)

### Detalhes do dispositivo com geração de QR Code

![Detalhes do dispositivo](docs/images/04-detalhes-dispositivo.jpeg)

## Tecnologias

- **Back-end:** Python e Django
- **Banco de dados:** PostgreSQL
- **Front-end:** HTML5, CSS3, JavaScript e Bootstrap
- **Versionamento:** Git e GitHub

## Como executar localmente

Pré-requisitos: Python 3, PostgreSQL e Git (comandos abaixo para Ubuntu).

### 1. Clone o repositório e crie o ambiente virtual

```bash
git clone https://github.com/Jarvis-01/Projeto.git
python3 -m venv env
source env/bin/activate
cd Projeto
pip install -r requirements.txt
```

### 2. Instale e configure o PostgreSQL

```sql
sudo apt update
sudo apt upgrade -y
sudo apt install postgresql postgresql-contrib -y
sudo systemctl start postgresql
sudo systemctl enable postgresql
sudo -u postgres psql

CREATE DATABASE bancotcc;
CREATE USER django WITH PASSWORD 'sua_senha';
ALTER ROLE django SET client_encoding TO 'utf8';
ALTER ROLE django SET default_transaction_isolation TO 'read committed';
ALTER ROLE django SET timezone TO 'America/Sao_Paulo';
GRANT ALL PRIVILEGES ON DATABASE bancotcc TO django;
\q
```

Se alterar nome do banco, usuário ou senha, ajuste também o settings.py na pasta projetoSD.

### 3. Rode as migrações e o servidor

```bash
./manage.py migrate
./manage.py runserver
```

## Autor

Jefferson Ferreira Aguilar — Sistemas de Informação, UFVJM.
