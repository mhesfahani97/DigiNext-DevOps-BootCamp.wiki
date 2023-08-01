## /local/docker-compose.yml 🐰 



***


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
`environment:` These environment variables are used to configure the MariaDB database.<br />
`MYSQL_DATABASE:` The name of the MySQL database to be created.<br />
`MYSQL_USER:` The username of the MySQL user with privileges on the database.<br />
`MYSQL_PASSWORD:` The password for the MySQL user.<br />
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
`links:` This establishes a link between the wp container and the db container.<br /> 
`volumes:` This section defines the volumes to mount in the container.<br /> 
`wp_files:/var/www/html:` This is where the WordPress files will be stored, allowing data persistence between container restarts.<br /> 
`environment:` These environment variables are used to configure the WordPress installation.<br /> 
`WORDPRESS_DB_HOST:` The hostname of the MySQL/MariaDB database server.<br /> 
`WORDPRESS_DB_NAME:` The name of the MySQL/MariaDB database where WordPress will store its data.<br /> 
`WORDPRESS_DB_USER:` The username of the MySQL/MariaDB user with privileges on the WordPress database.<br /> 
`WORDPRESS_DB_PASSWORD:` The password for the MySQL/MariaDB user.


***


```yaml
  ws:
    image: nginx:alpine
    depends_on:
      - wordpress-fpm
    ports:
      - 8085:80
    volumes:
      - ./conf.d:/etc/nginx/conf.d
      - wp_files:/var/www/html
```
`depends_on:` It ensures that the wp container starts before the Nginx container, so Nginx can forward PHP requests to the PHP-FPM container.<br />
`ports:` This sets up port mapping between the host and the container.<br />
`volumes:` This section defines the volumes to mount in the container.<br />
`./conf.d:/etc/nginx/conf.d:` It mounts the conf.d directory from the host to the /etc/nginx/conf.d directory in the Nginx container.<br />
`wp_files:/var/www/html:` It mounts the volume named wp_files into the container at the path /var/www/html. This ensures that the Nginx container has access to the same WordPress files as the wp container.<br />


***


