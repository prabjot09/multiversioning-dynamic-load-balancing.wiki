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


## NGINX: Additional Structures

## NGINX: Additional Functions

## Multiversioning Startup Script