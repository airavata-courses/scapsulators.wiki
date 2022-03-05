# Load Testing using 3 replicas
Baseline 3 machines of 16GB each assigned on Jetstream and 3 replica-pods spawned for each microservice.
* Regular load of 10,000 users is handled perfectly now!
* Load balancing ensures great throughput and each pod is being utilized optimally
* Minimal error rate observed of 0.02% and that too just for the `Registration` microservice requests that are Database-heavy operations.
* Total average-throughput rate observed to be 50 requests/second

### Load balancing in action 😎 
![image](https://user-images.githubusercontent.com/32123572/156895810-76fe285d-915c-41b6-8c95-e06248cfba1d.png)

### Above-par throughput and low error rate 💯 
![Capture](https://user-images.githubusercontent.com/32123572/156895888-8af6650a-b540-4e95-8e7c-2147190a4bd5.PNG)

## Key-takeaways
The system comfortably handles 10,000 users at a time when we have 3 replicas set up for each microservice.

Next, let's test at a higher load of 50,000 users at a time.
