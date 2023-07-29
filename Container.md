```bash 
version: "3.9"
```
It specifies the version of the Docker Compose file format being used.

***


```bash
services:
```
It is where you define the various services that make up your application.


***


```yaml
  db:
    container_name: data_base
    image: mariadb:10
    environment:
      MYSQL_DATABASE: "${MYSQL_DATABASE}"
      MYSQL_USER: "${MYSQL_USER}"
      MYSQL_PASSWORD: "${MYSQL_PASSWORD}"
      MYSQL_ROOT_PASSWORD: "${MYSQL_ROOT_PASSWORD}"
```
`db:` It defines service the MariaDB database container.<br />
`container_name:` This sets a custom name for the container.<br />
`image:` Specifies the Docker image to use for the container.<br />
`environment:` These environment variables are used to configure the MariaDB database.
`MYSQL_DATABASE:` The name of the MySQL database to be created.
`MYSQL_USER:` The username of the MySQL user with privileges on the database.
`MYSQL_PASSWORD:` The password for the MySQL user.
`MYSQL_ROOT_PASSWORD:` The password for the MySQL root user. This user has administrative privileges.



***


```yaml
  wp:
    image: wordpress:5-fpm-alpine
    links:
      - db
    volumes:
      - wp_files:/var/www/html
    environment:
      WORDPRESS_DB_HOST: "${WORDPRESS_DB_HOST}"
      WORDPRESS_DB_NAME: "${WORDPRESS_DB_NAME}"
      WORDPRESS_DB_USER: "${WORDPRESS_DB_USER}"
      WORDPRESS_DB_PASSWORD: "${WORDPRESS_DB_PASSWORD}"
```
`wp:` service defines the WordPress container running with PHP-FPM.<br />
'image:` Specifies the Docker image to use for the container.<br />
`links:` This establishes a link between the wp container and the db container.