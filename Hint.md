Tips for development
===
## Docker mysql
If you　start a MySQL instance on Docker, please see https://hub.docker.com/_/mysql
```bash
docker pull mysql:8.0.17
docker run --name mf-db -p 3306:3306 -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:8.0.17 --default-authentication-plugin=mysql_native_password
```