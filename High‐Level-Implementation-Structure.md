The implementation works using 3 groups of deployments:
1) **Service Instances**: All of the heavyweight and lightweight instances of the service being versioned.
2) **Load Balancing Container**: Runs the modified NGINX load balancer alongside a *Monitor Server* which allows outside interaction with the load balancer.
3) **Multiversioning Script**: *Launches* and *manages* all service instances. Responsible for autoscaling.

The following diagram shows the interactions between these components:
![image](https://github.com/prabjot09/multiversioning-dynamic-load-balancing/assets/77180065/ef1f1aa2-b549-4c67-becd-be423e33bc72)

## Runtime Execution:
1) *Multiversioning Script* launches the Load Balancing Container and a single heavyweight *Service Instance*.
2) *Multiversioning Script* periodically retrieves performance data from the *Monitor Server* which reads this data from the NGINX logs.
3) *Multiversioning Script* makes a decision to scale-in or scale-out the service.
4) *Multiversioning Script* requests the *Monitor Server* to update the configuration file of the load balancer if any changes have been made by the autoscaler. The *Monitor Server* will rewrite the configuration file and reload the NGINX program to apply these changes.
5) *Multiversioning Script* repeats steps (2)-(4) until it is terminated. Then, it terminates the *Load Balancing Container* and terminates all *Service Instances*