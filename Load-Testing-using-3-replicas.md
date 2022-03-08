# Specifications:
* Baseline 3 worker nodes of 16GB each assigned on `Jetstream`
* 3 replica-pods spawned for each microservice using `kubeadm`

## I. Let's try first with 3000 requests per microservice:
* Regular sustained load of 3000 requests is handled well for a period of 30 minutes.
* Load balancing ensures great throughput and each pod is being utilized optimally.
* Minimal error rate observed of 0.02% and that too just for the `Registration` microservice requests that are Database-heavy operations.
* Overall, average-throughput is approximately 50 requests/second.

### Aggregate highlights for Response-time per microservice:
![Agg-response-times-3-60000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/60000-requests/Agg-response-times-3-60000-requests.png)

### All Response-times per microservice over time
![Overall-response-times-3-60000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/60000-requests/Overall-response-times-3-60000-requests.png)

### Above-par throughput and low error rate 💯 
![Capture](https://user-images.githubusercontent.com/32123572/156895888-8af6650a-b540-4e95-8e7c-2147190a4bd5.PNG)



## II. Next, let's test at a higher load of 6000 requests at a time:
* Regular sustained load of 6000 requests is handled well for a period of 30 minutes.
* Load balancing ensures great throughput and each pod is being utilized optimally.
* Minimal error rate observed of 0.02% and that too just for the `Registration` microservice requests that are Database-heavy operations.
* Overall, average-throughput is approximately 50 requests/second.

### Aggregate highlights for Response-time per microservice:
![Agg-response-times-3-120000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/120000-requests/Agg-response-times-3-120000-requests.png)

### All Response-times per microservice over time
![Overall-response-times-3-120000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/120000-requests/Overall-response-times-3-120000-requests.png)

### Above-par throughput and low error rate 💯 
![Capture](https://user-images.githubusercontent.com/32123572/156898811-d888001e-5e2b-4fc5-a116-6ded1aa94be7.PNG)




## Key-takeaways
* The system handles 3000 requests and 6000 requests comfortably, when we have 3 replicas set up for each microservice.
* The requests aren't handled at the same time, rather there's some kind of sequential processing behavior.
* One potential improvement for throughput could be to exploit async-await functionality for concurrent requests at the `Gateway`.


## Load balancing in action 😎 
![image](https://user-images.githubusercontent.com/32123572/156895810-76fe285d-915c-41b6-8c95-e06248cfba1d.png)

> Note how the RAM usage for the `weather-reporter` (computation heavy microservice) is equally split over 3 replicas.

## II. Spike Testing : 
* Our system can handle a maximum of 4300 requests in a span of 60 secs with an acceptable error rate of 0.01% and a throughput of 48.6 requests/sec.

### Aggregate highlights for Response-time per microservice:
![Agg-response-times-3-60000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Spike-Testing/Agg-response-times-3.png)

### All Response-times per microservice over time
![Overall-response-times-3-60000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Spike-Testing/Overall-response-times-3.png)

## Key-takeaways
* We observed that our system was able to handle a load of 4300 requests/minute for a span of 60 secs with 0.01% error rate. 
* When we increased the load, we were getting a significant error rate. 
* From the graphs, we can infer that our python API and registration API are taking maximum time to execute requests. For python API, we have used in-built libraries to implement our logic that is causing significant delays in processing requests. The registration API involved writing a chinook of user information to the database which is time consuming. Also, the synchronous behavior of REST API’s implemented for inter microservice communication is causing delays in our system and limiting the capacity of our system.

> Next up: Testing with 5 replicas ([Link](https://github.com/airavata-courses/scapsulators/wiki/Load-Testing-using-5-replicas))