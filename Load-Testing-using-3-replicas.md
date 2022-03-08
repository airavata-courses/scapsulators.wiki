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


> Next up: Testing with 5 replicas ([Link](https://github.com/airavata-courses/scapsulators/wiki/Load-Testing-using-5-replicas))