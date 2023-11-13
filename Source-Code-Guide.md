The source code for this project can be divided into the following 3 categories:
1) Relevant Setup/Testing Files
2) NGINX Source Code Modifications: Added Structures and Functions
3) Multiversioning Startup Script

## Relevant Setup/Testing Files
These files are all found at the root directory of the repository, and are responsible for the setup of the project or evaluating its performance.
- **./Dockerfile**: Docker Image Definition of *Load Balancing Container* (contains NGINX and *Monitor Server*)
- **./microservices.py**: Python script that launches a multiversioned microservice and manages its configuration.
- **./monitoring_server.py**: Python script acting as the *Monitor Server*. It is used to listen to requests to read NGINX logs or update the load balancer configuration. 
- **./nginx.conf**: Sample configuration file for NGINX (Format is consistent with actual configuration file)
- **./proportion.sh**: Shell script that outputs the number of requests resolved by heavyweight vs lightweight replicas. Also, writes the results into a .csv file.
  - Run alongside the NGINX load balancer
  - Useful for testing the service quality of the responses
  - Used just for testing/results, not part of actual implementation
- **./demo.sh**: Shell script that runs project demo using the ZNN microservice. Visually displays response time and service quality metrics in real-time as the service runs.
- **./parse_rt.py**: Python code to display real-time performance metrics of a running microservice using matplotlib library. Used by the demo script.
- **./run.sh**: Shell script that starts the *Load Balancing Container* which includes NGINX and the *Monitor Server*.

Additionally, there are 3 relevant NGINX log files found in the root directory of the device:
1. **/var/log/nginx/access.log** – Response Time Data for each Request
2. **/var/log/nginx/error.log** – Logs Program Errors and Faults (Useful for Debugging)
3. **/var/log/nginx/usage.csv** – Stores the result of ./proportion.sh when this script is run.

## NGINX: Additional Structures
### Structure Relations
![image](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/assets/77180065/4fa499ba-a735-4499-bed7-50f385f3dc26)

### Structure Explanations
- **./src/http/ngx_http_upstream_round_robin.h**: Contains structure definitions for the system or service-instances
  - **ngx_http_upstream_rr_peers_t**: NGINX original structure which contains system-wide performance data and a list of each service instance.
  - **ngx_http_upstream_rr_peer_t**: NGINX original structure which represents each service-instance. Contains a structure for the associated service-instance.
    - *light*: This field is a pointer to the service instance if it is lightweight. Otherwise, NULL.
    - *heavy*: This field is a pointer to the service instance if it is heavyweight. Otherwise, NULL.
    - *version*: This field is a pointer to the service instance regardless of type. Hence, always non-NULL.
    - *pt*: Response Time SLA (aka Performance Target)

- **./src/http/ngx_http_request.h**






## NGINX: Additional Functions

## Multiversioning Startup Script