# Como alterar SQLite3 (DEFAULT) para PostgreSQL (NEW):

_**OBS:**_ > Apenas um usuário é o necessário para acessar todos seus DB em fase de development.
***

### Verifique se já há algo instalado com:
`$ dpkg -l | grep -i postgres`

### Se não tiver:

**Crie o arquivo em /etc/apt/sources.list.d/pgdg.list e inclua essa linha:**

`$ deb http://apt.postgresql.org/pub/repos/apt/YOUR_UBUNTU_VERSION_HERE-pgdg main`

**Importe o repositório e execute mais essa:**

`$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \`

  `sudo apt-key add -`

  `sudo apt-get update`

_**OBS:**_ > USE apt se quiser ver o progresso dos downloads, caso contrário: apt-get

`$ sudo apt-get install -y postgresql postgresql-contrib-9.6 libpq-dev pgadmin3 `
> Fonte: https://www.postgresql.org/download/linux/ubuntu/
***

### Habilite sua máquina para acessar o servidor PostgreSQL:

`$ sudo vim /etc/postgresql/9.1/main/postgresql.conf`

**Tire o comentário de:**

  `>> listen_addresses = 'localhost'`

### Altere a senha do usuário padrão do PostgreSQL:

`$ sudo -u postgres psql template1`

`template1=# ALTER USER postgres with encrypted password 'sua_senha';`

`template1=# \q`

### Altere a criptografia do usuário padrão para autenticação MD5:
 
`$ sudo vim /etc/postgresql/9.1/main/pg_hba.conf`

   `local 		all 		postgres 					md5`


### Restart no server Postgre:

`$ sudo /etc/init.d/postgresql restart`
***

### Criando nosso banco de dados e usuário (Concedendo totais privilégios):

**Acesse o prompt do PostgreSQL:**

`$ sudo -u postgres psql`

_**Dica:**_ > Sempre crie um banco para sua aplicação e outro chamado sentry

`postgres=# CREATE DATABASE nomedb;`

`CREATE DATABASE`

_**Explicação:**_ > Por padrão o PostgreSQL usa um sistema de autenticação chamado: _Peer Authentication_ para conexões locais, isso significa que se o nome do usuário do SO corresponder a um nome de usuário válido no postgres, esse usuário poderá efetuar login **sem autenticação adicional**.

`postgres=# CREATE USER myuser WITH PASSWORD 'mypassword';`

`CREATE ROLE`

### Dar todas as permissões from DB to MY_USER:

`postgres=# GRANT ALL PRIVILEGES ON DATABASE nomedb TO myuser;`

`GRANT`

_**Next steps:**_ > Configuraremos agora uns parâmetros de conexão para o usuário que acabamos de criar, isso acelera as operações de banco de dados, para que os valores corretos não precisem ser consultados e definidos sempre que uma conexão é estabelecida.
***

### Setar a codificação para UTF-8, ALTER ROLE (Alterar conta de usuário):

`postgres=# ALTER ROLE myuser SET client_encoding TO 'utf8';`

_**Explicação:**_ > Tipo de transação que é executado no banco, definimos abaixo o esquema de isolamento e transação padrão com _'read_committed'_ que bloqueia as leituras de transações não confirmadas:

`postgres=# ALTER ROLE myuser SET default_transaction_isolation TO 'read committed';`

### Definindo o Timezone Padrão:

`postgres=# ALTER ROLE myuser SET timezone TO 'America/Sao_Paulo';`

`postgres=#\q`

`EXIT`

> Fonte: https://docs.djangoproject.com/en/1.11/ref/databases/#optimizing-postgresql-s-configuration
***

### Vai até o projeto e instale a biblioteca do Postgre pro PY/DJANGO:

`$ cd /workspace/myProject`

`$ source .venv/bin/activate`

`$ pip install psycopg2`

### No settings do django:

    'default': {

        'ENGINE': 'django.db.backends.postgresql_psycopg2', #Padrão

        'NAME': 'mydb',                                     #Nome do seu banco

        'CONN_MAX_AGE': 60,                                 #Para setar a persistência de conexão para 60seg

        'USER': 'myuser',                                   #Seu usuário

        'PASSWORD': 'mypassword',                           #Sua senha

        'HOST': '127.0.0.1',                                #inet end

        'PORT': '',                                         # 8000 is default #Nem precisa pôr a porta, rodará na 8000 (para testes)

    }

### Em models, abaixo do import principal, cole:

`from django.utils.translation import ugettext_lazy as _`

### Para finalizar:

`$ python manage.py makemigrations ModelX`

`$ python manage.py migrate ModelX`
***

### Para exportar nosso DB temos que gerar um DUMP:

### Exportando ele para um arquivo.dump:

`postgres=# pg_dump mydb > bkp.dump`

_**ou:**_

`postgres=# pg_dump -f bkp.dump mydb`

### Importando ele para o nosso banco:
`postgres=# createdb mydb; psql mydb < bkp.dump`