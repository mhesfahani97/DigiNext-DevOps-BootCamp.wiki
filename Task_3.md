***
# HAProxy_Learning/haproxy.cfg 🥇 

<p align="center">
  <img width="300" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/920b23c4-ae2e-4771-b9b3-eda719c85e69">
</p>

## Global Settings
```cfg
   global
       log             127.0.0.1 local2
       chroot          /var/lib/haproxy
       pidfile         /var/run/haproxy.pid
       maxconn         4000
       user            haproxy
       group           haproxy
       daemon
```
   This section defines global settings for the HAProxy instance:
   - `log`: Specifies that log messages should be sent to the local syslog server at IP address 127.0.0.1, using the facility local2.
     - `Syslog` is a standard for logging messages in a Unix-like operating system. Facilities are used to categorize and route log messages 
       to different destinations, such as log files.
     - `local2` is a facility in the syslog system that allows you to categorize and route HAProxy's log messages to a specific destination 
       for monitoring and troubleshooting. If you're not concerned about using a specific facility, you can simply omit the facility part 
       and specify only the IP address, like log 127.0.0.1.
   - `chroot`: When you use chroot, you're essentially creating a `chroot jail` for a process. This jail restricts the process and its child processes to a specific directory and its subdirectories. They cannot access files or directories outside of this jail, even if they exist on the actual system.
   - `pidfile`: Specifies the file where the process ID (PID) will be stored.
   - `maxconn`: Limits the maximum number of concurrent connections the HAProxy instance can handle.
   - `user` and `group`: Sets the user and group that the HAProxy process will run as for security reasons.
   - `daemon`: Instructs HAProxy to run as a background daemon.  
## Defaults
```cfg
‍‍‍   defaults
       mode                    http
       log                     global
       option                  httplog
       option                  dontlognull
       option http-server-close
       option forwardfor       except 127.0.0.1/8
       option                  redispatch
       retries                 3
       timeout http-request    10s
       timeout queue           1m
       timeout connect         10s
       timeout client          1m
       timeout server          1m
       timeout http-keep-alive 10s
       timeout check           10s
       maxconn                 3000
```
   - `mode`: Specifies the mode of operation as HTTP.
   - `log`: Refers to the previously defined global log settings.
   - `option` directives set various options.
     - `httplog` HAProxy will log various details about incoming HTTP requests and outgoing HTTP responses. This can include details like 
        client IP addresses, HTTP methods (GET, POST, etc.), requested URLs, response codes, response sizes, and more.
     - `dontlognull` HAProxy will skip logging requests that don't have any payload data, such as health checks or keep-alive.
     - `http-server-close` to close the server-side connection after each request.
     - `forwardfor` to add the client's IP address to the request header.
     - `redispatch` HAProxy will continually monitor the health of backend servers. If a server becomes unavailable HAProxy will stop 
        sending requests to that server and will redistribute those requests to the remaining healthy servers.
   - `retries` Sets the number of times a connection to a server will be retried if it fails.
   - `timeout` This sets the maximum amount of time.
     - `http-request 10s` HAProxy will wait for an HTTP request header to be fully received from the client.
     - `queue 1m` The time a request can spend in the queue waiting to be forwarded to a backend server.
     - `connect 10s` The time allowed for a connection to be established between HAProxy and a backend server.
     - `client 1` The time a client (usually a user's browser) is allowed to be connected to HAProxy while waiting for a response.

   - ‍‍‍‍‍`maxconn‍` Sets the maximum number of concurrent connections per frontend.
## Frontend Configuration
```cfg
   frontend main 
       bind *:80
       use_backend back_nginx
```
   This section defines a frontend named "main" that listens on all available IPv4 addresses on port 80. The incoming requests to this port will be forwarded to the backend named "back_nginx" using the 'use_backend' directive.
## Backend Configuration
```cfg
   backend back_nginx
       balance roundrobin
       server web1 web1:80 check
       server web2 web2:80 check
       server web3 web3:80 check

```
   This section defines a backend named "back_nginx" with the following settings:
   - `balance roundrobin`: Specifies the load balancing algorithm to be round-robin, which distributes requests evenly among the listed servers.
   - `server` directives define backend servers with their names and IP:port combinations. The 'check' keyword indicates that HAProxy should periodically check the server's health.
***

# HAProxy_Task/haproxy2.cfg

<p align="center">
  <img width="450" height="300" src="https://github.com/mhesfahani97/DigiNext-DevOps-BootCamp/assets/110684930/98c6c826-2905-4988-81ff-7f9d22a80beb">
</p>


This HAProxy configuration is designed to perform path-based load balancing for incoming HTTP requests. It routes requests to different backend servers based on the paths specified in the URL. The configuration ensures that requests with specific paths are directed to corresponding backend servers.

```plaintext
frontend main
    bind *:80
```
The `frontend` section defines the listener for incoming requests on port 80. It indicates that HAProxy should listen on all available IP addresses (`*`) on port 80.

```plaintext
    use_backend back_a if { path /a } || { path_beg /a/ }
    use_backend back_b if { path /b } || { path_beg /b/ }
    use_backend back_c if { path /c } || { path_beg /c/ }
```
The `use_backend` directives within the `frontend` section define how incoming requests should be routed to different backend servers based on the path in the URL. Requests with paths that match `/a` or start with `/a/` are directed to `back_a` backend. Similarly, requests with paths matching `/b` or starting with `/b/` are sent to `back_b` backend, and requests with paths matching `/c` or starting with `/c/` are sent to `back_c` backend.

```plaintext
backend back_a
    http-request replace-path /a(/)?(.*) /\2
    server vm1 192.168.100.2:80 check
```
Each `backend` section represents a different backend server. Here, `back_a` is associated with a server at `192.168.100.2` on port 80. The `http-request replace-path` directive modifies the request path before forwarding it to the backend server. In this case, it removes `/a` or `/a/` from the beginning of the path.

```plaintext
backend back_b
    http-request replace-path /b(/)?(.*) /\2
    server vm2 192.168.100.3:80 check
```
`back_b` and `back_c` backends are defined similarly, but they are associated with different backend servers (`192.168.100.3` and `192.168.100.4` respectively). The `http-request replace-path` directive is used to adjust the path before forwarding the request.

```plaintext
backend back_c
    http-request replace-path /c(/)?(.*) /\2
    server vm3 192.168.100.4:80 check
```

**Usage Explanation:**

This configuration is useful when you have multiple services hosted on different backend servers, and you want to route requests based on specific paths in the URL. For instance, requests to `/a` would be handled by one server (`vm1`), requests to `/b` by another server (`vm2`), and requests to `/c` by yet another server (`vm3`).

By utilizing path-based load balancing, you can efficiently distribute traffic across different backend servers based on the specific requirements of your application. This is particularly valuable for scenarios where you want to segregate functionality into distinct backend services, all accessible through a single public IP and port.  
Feel free to use this text in your GitHub wiki. If you have any more questions or need further assistance, please don't hesitate to ask!