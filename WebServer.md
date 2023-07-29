***
# What is a webserver?
A web server is a software application that serves web content to clients, typically web browsers, in response to their requests. It handles HTTP requests from clients and delivers web pages, images, files, and other resources over the internet. 

📷 [REF](https://ruslanspivak.com/lsbaws-part1/)
## Why NGINX?
1- High Performance: Nginx is known for its excellent performance and low resource usage, making it efficient in handling a large number of concurrent connections and high traffic loads.<br />
2- Scalability: It's designed to be highly scalable, making it suitable for both small projects and large-scale applications.<br />
3- Load Balancing: Nginx can distribute incoming traffic across multiple backend servers, ensuring optimal resource utilization and preventing server overload.<br />
4-Reverse Proxy: Nginx can act as a reverse proxy, forwarding requests to backend applications, which helps improve security and simplifies application deployment.<br />
5- Caching: It supports caching of static content, reducing the load on backend servers and improving response times for frequently accessed resources.<br />
6- Easy Configuration: Nginx's configuration syntax is straightforward, making it easy to set up and customize according to specific needs.<br />
7- Open Source: Nginx is open-source software, meaning it's free to use, and its source code is accessible for further customization and troubleshooting.<br />
8- Community and Support: It has a large and active community, providing extensive documentation, tutorials, and community support.


📷 [REF](https://www.freecodecamp.org/news/an-introduction-to-nginx-for-developers-62179b6a458f/)


### let's start 🐤 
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