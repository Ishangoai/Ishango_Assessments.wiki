## Postgres
### Creating the Postgres DB on the server
To create a Postgres DB on the Ubuntu 20.04 environment running on the server, the following steps were performed:

**Installing PostgreSQL**
* To install PostgreSQL, first install docker: `snap install docker`
* Then pull the postgres image from docker-hub: `docker pull postgres`
* Run the image: `docker run -d --rm -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=password -p 127.0.0.1:5432:5432 -v $HOME/docker/volumes/postgres:/var/lib/postgresql/data --name pg-docker postgres`

 
[Don’t install Postgres. Docker pull Postgres](https://medium.com/hackernoon/dont-install-postgres-docker-pull-postgres-bee20e200198) 

[How To Install PostgreSQL on Ubuntu 20.04 Quickstart  | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart)

### Accessing Postgres
After the docker app is run, the table will appear in the running container.
* enter psql: `docker exec --tty --interactive pg-docker psql -U postgres`
* List all DBs: `\l`
* Connect to the ishango database: `c ishango`
* List the the tables: `\dt`
* Output the first few lines of a Table: `TABLE ghana2022 LIMIT 5;`
* delete the table: `drop table ghana2022;`
* quit postgres: `\q`

### Blogs

Pandas dataframe to a DB:
https://towardsdatascience.com/using-just-one-line-of-code-to-write-to-a-relational-database-3ed08a643c5f