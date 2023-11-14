# Implementation Documentation
This Wiki outlines the implementation details of the load balancing and autoscaling which supports *multiversioning* of microservices.

# Table of Contents
- [**High-level Implementation Structure**](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/High%E2%80%90Level-Implementation-Structure)
  - [Structure Diagram](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/High%E2%80%90Level-Implementation-Structure#overall-structure)
  - [Runtime Execution](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/High%E2%80%90Level-Implementation-Structure#runtime-execution)

- [**Source Code Guide**](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Source-Code-Guide)
  - [Relevant Setup/Testing Files](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Source-Code-Guide#relevant-setuptesting-files)
  - [NGINX: Additional Structures](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Source-Code-Guide#nginx-additional-structures)
  - [NGINX: Additional Functions](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Source-Code-Guide#nginx-additional-functions)
  - [Multiversioning Startup Script](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Source-Code-Guide#multiversioning-startup-script)

- [**Compiling and Setup for Development**](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Compiling-and-Setup-for-Development)
  - [Compiling and Running NGINX Source Code](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Compiling-and-Setup-for-Development#modifying-and-developing-with-nginx)
  - [NGINX Configuration Setup](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Compiling-and-Setup-for-Development#nginx-configuration-setup)
  - [Building NGINX Docker Image](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Compiling-and-Setup-for-Development#building-the-nginx-docker-image)
  - [Configuring Multiversioning Script](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Compiling-and-Setup-for-Development#configuring-multiversioning-script)

- [**Running the Project**](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Running-the-Project)
  - [Running the ZNN Microservice](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Running-the-Project#running-the-znn-microservice)
  - [Running a General Multiversioned Microservice](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Running-the-Project#running-a-general-multiversioned-microservice)

- [**Load Testing**](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/wiki/Load-Testing)
