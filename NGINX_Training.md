***


# Let's Check nginx1.conf 🐧 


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