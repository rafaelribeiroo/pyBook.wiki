**Como alterar SQLite3 para PostgreSQL:**

Lembrando que apenas um usuário para trabalho local já está bom, só dar permissão pra ele em todos os projetos.

**Verifique se já há algo instalado com:**

```
#!python

$ dpkg -l | grep -i postgres

```

Se não tiver:

```
#!python
#Fonte: https://www.postgresql.org/download/linux/ubuntu/
# Crie um arquivo em /etc/apt/sources.list.d/pgdg.list e adicione essa linha:
$ deb http://apt.postgresql.org/pub/repos/apt/YOUR_UBUNTU_VERSION_HERE-pgdg main
# Importe o repositório e execute mais essa:
$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
  sudo apt-key add -
  sudo apt-get update
#Nas últimas versões do ubuntu não é mais necessário utilizar o -get, apenas o apt.
$ sudo apt-get install -y postgresql postgresql-contrib-9.6 libpq-dev pgadmin3 
```

**Habilite sua máquina para acessar o servidor PostgreSQL:**

```
#!python

$ sudo vim /etc/postgresql/9.1/main/postgresql.conf
#i para inserção
#Tire o comentário de: 
  >> listen_addresses = 'localhost'
```

**Altere a senha do usuário padrão do PostgreSQL:**

```
#!python

$ sudo -u postgres psql template1
template1=# ALTER USER postgres with encrypted password 'sua_senha';
template1=# \q
```

**Altere a criptografia do usuário padrão para autenticação MD5**
 
```
#!python

$ sudo vim /etc/postgresql/9.1/main/pg_hba.conf
i para inserção
   local 		all 		postgres 					md5
```


**Restart no server Postgre**

```
#!python

$ sudo /etc/init.d/postgresql restart
```

**Criando nosso banco de dados e usuário (o concedendo totais privilégios):**


```
#!python

#Para ir direto ao prompt do postgres
$ sudo -u postgres psql
#Dica: Sempre crie um banco para sua aplicação e outro chamado sentry
postgres=# CREATE DATABASE nomedb;
CREATE DATABASE
#Por padrão o PostgreSQL usa um sistema de autenticação chamado Peer Authentication para conexões locais, isso significa que se o nome do usuário do SO corresponder a um nome de usuário válido no postgres, esse usuário poderá efetuar login sem autenticação adicional.
postgres=# CREATE USER myuser WITH PASSWORD 'mypassword';
CREATE ROLE
#Dar todas as permissões do banco para o meu usuário
postgres=# GRANT ALL PRIVILEGES ON DATABASE nomedb TO myuser;
GRANT
```

**Configuraremos agora uns parâmetros de conexão para o usuário que acabamos de criar, isso acelera as operações de banco de dados, para que os valores corretos não precisem ser consultados e definidos sempre que uma conexão é estabelecida.**

```
#!python


#Fonte: https://docs.djangoproject.com/en/1.11/ref/databases/#optimizing-postgresql-s-configuration
#Setar a codificação para UTF-8, ALTER ROLE (Alterar conta de usuário)
postgres=# ALTER ROLE myuser SET client_encoding TO 'utf8';
#Tipo de transação que é executado no banco, definimos abaixo o esquema de isolamento e transação padrão com 'read_committed' que bloqueia as leituras de transações não confirmadas 
postgres=# ALTER ROLE myuser SET default_transaction_isolation TO 'read committed';
#Timezone Padrão
postgres=# ALTER ROLE myuser SET timezone TO 'America/Sao_Paulo';
postgres=#\q
EXIT
```

**Vai até o projeto e instale a biblioteca do postgre para python:**

```
#!python

$ cd /workspace/myProject
$ source .venv/bin/activate
$ pip install psycopg2
```


**No settings do django:**

```
#!python

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2', #Padrão
        'NAME': 'mydb',  #Nome do seu banco
        'CONN_MAX_AGE': 60, #Para setar a persistência de conexão para 60seg
        'USER': 'myuser', #Seu usuário
        'PASSWORD': 'mypassword', #Sua senha
        'HOST': '127.0.0.1', #inet end
        'PORT': '', # 8000 is default #Nem precisa pôr a porta, rodará na 8000 (para testes)
    }
}

```

**Em models, abaixo do import principal, cole:**

```
#!python

from django.utils.translation import ugettext_lazy as _

```

**Para finalizar:**

```
#!python

$ python manage.py makemigrations ModelX
$ python manage.py migrate ModelX
```

**Para exportar nossa banco temos que gerar um DUMP:**

Exportando ele para um arquivo.dump
`postgres=# pg_dump mydb > bkp.dump`
ou
`postgres=# pg_dump -f bkp.dump mydb`
Importando ele para o nosso banco
`postgres=# createdb mydb; psql mydb < bkp.dump`