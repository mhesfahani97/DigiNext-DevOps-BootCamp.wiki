***
# WP_Task/docker-compose.yml 🐰 

<p align="center">
  <img width="300" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/ca444bc6-3dec-4fbf-838c-8b008a70ce34">
</p>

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

# WP_Task/conf.d/nginx.conf 🐤

<p align="center">
  <img width="600" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/ddf5a37e-cd10-4078-979d-155dc4534456">
</p>

***
```bash
 server {
  listen 80;
  listen [::]:80;
  server_name localhost;
```
`server {` This block marks the beginning of the server configuration.<br />
`listen 80;` Nginx will listen on port 80 for incoming HTTP requests.<br />
`listen [::]:80;` Similar to the previous line, but this is for IPv6 connections.<br />
`server_name localhost;` This is the server name that Nginx will respond to.
***
```bash
root /var/www/html;
```
`root` Sets the document root directory for the server.<br />
`/var/www/html;` The path where the server will look for the website files.
***
```bash
access_log on;
```
The access log provides valuable information about client requests, such as the requested URLs, response status codes, client IP addresses, user agents, and more.
***
```bash
index index.php;
```
`index` Defines the index files that Nginx will look for if a directory is requested.<br />
`index.php` The server will look for an "index.php" file first and use it if available.
> for example:<br />
   - If a user visits localhost:8085, Nginx will first look for index.php in the root directory (/var/www/html). If index.php exists, it will serve that file, and the PHP code inside index.php will be executed.<br />
   - If there is no index.php in the root directory, Nginx will return a directory listing (if directory listing is enabled), or it may show 
    a "403 Forbidden" error, depending on your configuration.
***
```bash
server_tokens off;
```
If server_tokens is set to on, Nginx will include the server version in HTTP response headers and error pages, potentially disclosing sensitive information.
***
```bash
location / {
  try_files $uri $uri/ /index.php?$args;
}
```
`The location / { ... }` block matches any request that starts with the base URL of your website.<br />
`try_files` directive is used to attempt different files or paths in sequence to serve the requested resource.<br />
 - `$uri` This variable represents the requested URI, which is the path portion of the URL.
 - `$uri/` This is similar to $uri, but with an added trailing slash. This is useful for directories.
 - `/index.php?` This is the last option to try. If Nginx cannot find an actual file or directory for the requested URI, it will pass the request to index.php, the entry point of your web application. 
 - `$args` variable represents any query string parameters that were included in the original request.
> Scenario 1: The user visits http://example.com/my-post-title/.

 - Nginx will try to find a file or directory matching /my-post-title/. If it exists (e.g., a static file or a directory), it will be served directly. If not, Nginx will pass the request to index.php with the query string intact, so WordPress can handle the request and display the correct content for the "my-post-title" page.

> Scenario 2: The user visits http://example.com/nonexistent-page/.

 - Result: Nginx will try to find a file or directory matching /nonexistent-page/. Since no such file or directory exists, Nginx will pass the request to index.php with the query string (?$args), allowing WordPress to handle the request as a potential post or page that doesn't exist.
***
```bash
location ~ \.php$ {
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  fastcgi_pass wordpress-fpm:9000;
  fastcgi_index index.php;
  include fastcgi_params;
  fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
  fastcgi_param SCRIPT_NAME $fastcgi_script_name;
}
```
`location ~ \.php$ {:` This location block handles requests for PHP files.<br />
`fastcgi_split_path_info ^(.+\.php)(/.+)$;` This line is used for splitting the path to the PHP script to provide additional information to the FastCGI server.<br />
`fastcgi_pass wordpress-fpm:9000;` This line specifies the FastCGI server address that will process PHP scripts. In this case, it's set to "wordpress-fpm" on port 9000, which is commonly used when running PHP applications in Docker containers.<br />
`fastcgi_index index.php;` Similar to the previous "index" directive, this specifies that "index.php" is the default file to look for if a PHP script is requested without a specific filename.<br />
`include fastcgi_params;` This line includes FastCGI parameters that are typically used to set up communication with the PHP FastCGI process.<br />
'fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;' Sets the value of the "SCRIPT_FILENAME" FastCGI parameter to the full path of the PHP script being executed.<br />
`fastcgi_param SCRIPT_NAME $fastcgi_script_name;` Sets the value of the "SCRIPT_NAME" FastCGI parameter to the actual path of the PHP script.<br />
***
# WP_Task/Nginx/nginx1.conf 🐧

<p align="center">
  <img width="500" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/56b8477b-761b-41f7-a5fb-8938676ba76d">
</p>

***

```nginx
user esi;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;
```
`user esi;` Sets the user under which the Nginx worker processes will run.<br />
`worker_processes auto;` Nginx will automatically determine the number of worker processes based on the available CPU cores.<br />
`error_log /var/log/nginx/error.log;` Specifies the path where Nginx will log error messages.<br />
`pid /run/nginx.pid;` Sets the path to the file where the Nginx master process ID (PID) will be stored. which is the parent process that manages all the worker processes


***
```nginx
events {
        worker_connections 2048;
}
```
`events:` This block configures various event-related settings for Nginx.<br />
`worker_connections 2048;` Sets the maximum number of connections that each worker process can handle concurrently.

***


```nginx
http {
        server {
                listen  80;

                location / {
                        error_log /var/log/nginx/error_root.log;
                        access_log /var/log/nginx/access_root.log;
                        root /var/www/nginx ;
                        index index.html;
                }

                location /301 {
                        return 301 http://llinux.ir;
                }

                location /302 {
                        return 302 http://llinux.ir;
                }

                location /404 {
                        return 404;
                }

        }
}
```
`http` This block contains the main configuration for HTTP-related settings in Nginx.<br />
`server:` This block defines an HTTP server configuration.<br />
`listen 80;` Configures the server to listen on port 80 for incoming HTTP requests.<br />
`location /` It handles requests made to the root URL of the server.<br />
`error_log /var/log/nginx/error_root.log;` Sets the path where Nginx will log error messages for requests handled by root location.<br />
`access_log /var/log/nginx/access_root.log;` Sets the path where Nginx will log successful requests handled by root location.<br />
`root /var/www/nginx;` Sets the root directory from which Nginx will serve files for requests that match root location.<br />
`index index.html;` Specifies the default file to serve when a directory is requested.<br />
`return 301 http://llinux.ir;` Returns a 301 HTTP status code (Moved Permanently) with a redirection URL of http://llinux.ir.<br />
`return 302 http://llinux.ir;` Returns a 302 HTTP status code (Found) with a redirection URL of http://llinux.ir.<br />
`return 404;` Returns a 404 HTTP status code (Not Found).
***
# WP_Task/Nginx/nginx2.conf 🐅 

<p align="center">
  <img width="500" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/22b5d378-145a-4299-b5a9-32b61128983f">
</p>

***

```nginx
load_module /usr/lib/nginx/modules/ngx_stream_module.so;
user esi;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;
```
`load_module /usr/lib/nginx/modules/ngx_stream_module.so;` Just load stream module.<br />
`user esi;` Sets the user under which the Nginx worker processes will run.<br />
`worker_processes auto;` Configures the number of worker processes that Nginx will spawn to handle incoming requests.<br />
`error_log /var/log/nginx/error.log;` Specifies the path where Nginx will log error messages.<br />
`pid /run/nginx.pid;` Sets the path to the file where the Nginx master process ID (PID) will be stored.
***
```nginx
events {
        worker_connections 2048;
}
```
Sets the maximum number of connections that each worker process can handle concurrently.
***
```nginx
stream {
        upstream tcp_check {
                server 127.0.0.1:81;
                server 127.0.0.1:82;
        }
        server {
                listen 8081;
                proxy_pass tcp_check;
        }
}
```
`stream:` This block is used for configuring TCP and UDP stream handling.<br />
`upstream tcp_check` This means the traffic will be forwarded to these servers for TCP stream processing.<br />
`server` This is the stream server block.<br />
`listen 8081;` Configures the stream server to listen on port 8081 for incoming TCP connections.<br />
`proxy_pass tcp_check;` Forwards incoming TCP traffic to the tcp_check upstream group, using the IP hash load balancing method.
***
```nginx
http {
        upstream lb {
                ip_hash;
                server 127.0.0.1:81;
                server 127.0.0.1:82;
        }
        server {
                listen  80;
                location / {
                        error_log /var/log/nginx/error_root.log;
                        access_log /var/log/nginx/access_root.log;
                        proxy_pass http://lb;
                }
        }
        server {
                listen 81;
                location / {
                        root /var/www/nginx/server1;
                }
        }
        server{
                listen 82;
                location / {
                        root /var/www/nginx/server2;
                }
        }
}

```
`http` This block contains the main configuration for HTTP-related settings in Nginx.<br />
`upstream lb` This means the HTTP traffic will be forwarded to two servers on 127.0.0.1 with ports 81 and 82 for load balancing.<br />
`proxy_pass http://lb;` lb will distribute the traffic between the two defined servers (127.0.0.1:81 and 127.0.0.1:82) using the IP hash load balancing method.
***
# WP_Task/Nginx/nginx3.conf 🐦  

<p align="center">
  <img width="500" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/48dfed66-7b84-4003-8a68-5b8ef5f43848">
</p>

***

```nginx
user esi;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

events {
        worker_connections 2048;
}

http {
        limit_conn_zone $server_name zone=new_zone:5m;
        limit_req_zone $binary_remote_addr zone=onerps:10m rate=1r/s;

```
`limit_conn_zone $server_name zone=new_zone:5m;` Defines a shared memory zone named "new_zone" with a size of 5 megabytes. This is used for connection rate limiting based on the server name.<br />
`limit_req_zone $binary_remote_addr zone=onerps:10m rate=1r/s;` Defines a shared memory zone named "onerps" with a size of 10 megabytes. This is used for request rate limiting based on the remote client's IP address, allowing 1 request per second.
***
```nginx
        server {
                listen 80;
                root /var/www/nginx/;
                location / {
                }
                location /auth {
                        error_log /var/log/nginx/error_auth.log;
                        access_log /var/log/nginx/access_auth.log;
                        satisfy all;
                        allow 127.0.0.1;
                        deny all;
                        auth_basic      "Esi security";
                        auth_basic_user_file /etc/nginx/.htpasswd;
                }
```
`satisfy all;` This directive specifies how access control should be evaluated for the location. The all option means that both the allow and deny directives must be satisfied.<br />
`allow 127.0.0.1;` Allows access only from the IP address 127.0.0.1 (localhost).<br />
`deny all;` Denies access to all other IP addresses that do not match the "allow" directive.<br />
`auth_basic "Esi security";` Displays the specified text ("Esi security") in the authentication prompt when accessing this location.<br />
`auth_basic_user_file /etc/nginx/.htpasswd;` Specifies the file containing the user credentials for basic authentication. The file's path is /etc/nginx/.htpasswd.
***
```Nginx
                location /test_zone {
                        limit_rate 50k;
                        limit_conn new_zone 1;
                        limit_req zone=onerps burst=5;
                }
        }

}
```
`limit_rate 50k;` Sets a limit on the response rate for requests to this location.<br />
`limit_conn new_zone 1;` Limits the number of connections allowed per IP address to 1 for this location.<br />
`limit_req zone=onerps burst=5;` Sets a request rate limit of 1 request per second, with a burst of up to 5 requests for this location. If you receive 5 requests simultaneously, all 5 will be allowed, but any additional requests during the same second will be delayed or denied until the rate drops below 1 request per second.
***