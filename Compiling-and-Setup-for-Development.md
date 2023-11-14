To modify the load balancing of this project you must:
1) *Compile* the modified NGINX code
2) *Setup* the load balancer's configuration.
2) *Build* a new Docker image for the newly compiled code
3) *Configure* the multiversioning script to use the new image.

<br>

## Modifying and Developing with NGINX
### Compiling NGINX
1) Download/Clone this repository and navigate to the root repository.
2) Set up the compile configuration with the following command:
```
./configure --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_random_index_module --with-http_secure_link_module --with-http_stub_status_module --with-http_auth_request_module --with-threads --with-stream --with-http_slice_module --with-mail --with-file-aio --with-ipv6 --with-http_v2_module --with-cc-opt='-O2 -g -pipe -Wall -lm -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector --param=ssp-buffer-size=4 -m64 -mtune=generic' --with-http_realip_module --without-http_rewrite_module
```
3) Compile the code with the following commands:
    1) ``sudo make``
    2) ``sudo make install``


### Running Compiled NGINX Code
- **Running** NGINX (must not be already running): 
```sudo nginx```
- **Stopping** NGINX (must be already running): 
```sudo nginx -s stop```
- **Restarting** NGINX to apply NGINX configuration changes (must be already running): 
```sudo nginx -s reload```
<br>

## NGINX Configuration Setup
All changes to the configuration are done by updating the **/etc/nginx/nginx.conf** file in the root directory.

**Notes**
1) In order to apply these changes while NGINX is already running, we must restart NGINX ``sudo nginx -s reload``
2) All relevant changes to the configuration are applied in the `http` block of the configuration file.

### Configuration File Format
![image](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/assets/77180065/f5df66eb-67a8-4b89-898f-9735fd77f23d)

- Each instance of the service (regardless of type) must be defined with a `server` directive within the `upstream` block.
- The performance target (**pt**) must be defined only once, at the end of a `server` directive. 

<br>

## Building the NGINX Docker Image
**Image Dockerfile**: **./Dockerfile** (from root directory of this repository)
- The image is based on the GCC C compiler and contains the compiled NGINX code.
- It exposes 2 ports for different programs:
  - **Port 3333**: Load Balancing Service
  - **Port 8080**: Monitor Server (used by outside programs to retrieve performance data produced by NGINX hosted at port 3333)
- On Container Start-up: Run the **./run.sh** script (found in root directory of repository). Runs 3 simultaneous commands:
  - `nginx`: Runs the NGINX load balancer
  - `sh proportion.sh`: Runs shell script to read NGINX logs and periodically output service quality statistics.
  - `python3 monitoring_server.py`: Runs Python server used by programs outside the container to communicate with NGINX.

<br>

## Configuring Multiversioning Script
Currently, there are 2 configurable parameters of the multiversioning system that are hard-coded in the script. These must be modified by changing the values in the script itself.
1) **Load Balancer Image**: Specify the image of NGINX that should be used for load balancing using the `nginx_img` variable in the `main` function. Note that this image must support the 2 previously outlined services (*Load Balancer* and *Monitor Server*).
2) **Monitoring Interval**: Specify how long the script waits (in seconds) until it can update the autoscaling configuration of the system using the `interval` field of the `LoadBalancerClient` class. Currently set to 15 seconds.