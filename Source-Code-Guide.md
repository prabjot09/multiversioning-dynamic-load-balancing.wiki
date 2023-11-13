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
  - **ngx_http_request_t**: NGINX original structure representing a user request.
    - *version*: This field is a pointer to the service instance allocated to process this request.
    - *enter_time*: This field is a pointer to the associated node in the list of request arrival times.
    - Various performance and request ordering fields.
  - **custom_versioned_server_t**: Records data relevant to the server (a heavyweight or lightweight instance of the service).
    - *Id*: 4 if heavyweight, 2 if lightweight.
    - *req_times*, *req_tail*: Singly linked list recording the times that each request is recieved.
    - *old_requests*: Records data on the oldest requests being processed currently.
    - *basic_probability*, *rt_probability*: Not implemented yet; meant to record variance in the average request processing time, and the standard deviation of the predicted response times to the actual response times.
    - Several metrics to record the current load and response times.
  - **req_time_t**: Singly Linked list structure where each node contains the arrival time of a request (from oldest to most recent)
    - *sec*, *msec*: Records the second and millisecond of arrival time
    - *no*: Records the corresponding request number
  - **int_list_t**: Singly Linked list structure for a list of numbers
  - **probability_distribution_t**: Records values required to compute the mean and variance for the last X values (works as a sliding window or moving average)
    - Uses the *int_list_t* structure to hold a list of values
    - *size_count*: Records the length of the list.
    - *sum*: Records the sum of all the values in the list. Used to compute the mean.
    - *squared_error_sum*: Records the sum of all squared error terms in the list. Used to compute the variance.
  - **old_requests_t**: Records a list of the oldest requests yet to finish, and their total processing time so far.
    - Records information of requests that would be amongst the oldest 20%.
    - *time_sum*: Records the total processing/wait time of all 20% oldest requests.
    - *req_count*: Records the number of requests accounted for in the oldest 20%.
    - *recent_req*: Records a pointer to the list of request arrival times pointing to the most recent amongst the 20% oldest requests.
      - *recent_req_num*: Records the corresponding number of this request.
    - *updated_sec*, *updated_msec*: Records the last time this structure was updated in updated_sec, updated_msec fields.

## NGINX: Additional Functions
We have made 2 modifications to NGINX Open Source to meet the requirements of the implementation. 
1) We modified the request routing process in order to implement the custom load balancing strategy. 
2) We modified the performance logging process to log additional metrics and update the metrics being used by the load balancing strategy to reflect the current performance of the service. 

The following source code files have been modified:
- **./src/http/ngx_http_upstream.c**: NGINX Configuration File Parser
  - *ngx_http_upstream_server* Function: Handles the parsing of the “upstream” block of the "http" portion of the NGINX configuration file. In particular, the specification of a **performance target (pt)** was added.

- **./src/http/ngx_http_upstream_round_robin.c**: Request Routing Logic that has 2 major parts:
  1. Initialize data structures to record data for each instance while distinguishing between heavyweight and lightweight versions.
      1. *custom_server_init* Function: A helper function to initialize the *custom_versioned_server_t* structure to initial values.
      2. *ngx_http_upstream_init_round_robin* Function: Initializes the request routing configuration using the extracted info from the config file. Note, that the implementation reuses the 'weight' field of the servers from the original round robin implementation provided by NGINX. However, we use the 'weight' field to store the type of the service instead (i.e. lightweight or heavyweight).
  2. Custom Implementation of the Request Routing Decision:
      1. *ngx_http_upstream_buffer_request_data* Function: Records some performance values by assigning them directly to each request data structure. This makes these values accessible when they are logged by NGINX, because we only have access to the request data structure at log-time.
      2. *ngx_http_upstream_rr_get_peer* Function: Selects the specific server to send the request to. Iterates through all possible lightweight and heavyweight instances to make this decision based on the load and system performance.

- **./src/http/modules/ngx_http_log_module.c**: Performs the per-request logging and Updates the relevant performance metrics
  - *ngx_http_log_request_time* Function: Performs all logging and performance tracking for each individual request after a response is sent.
  - *custom_system_monitor_capacity* Function: Logs overall system performance in 5 second intervals. This information is eventually read by the autoscaling done by the *Multiversioning Script*





## Multiversioning Startup Script