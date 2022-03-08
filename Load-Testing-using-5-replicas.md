# Specifications:
* Baseline 3 worker nodes of 16GB each assigned on `Jetstream`
* 5 replica-pods spawned for each microservice using `kubeadm`.

## I. Using 6000 requests per microservice
* Regular sustained load of 6000 requests is handled well for a period of 30 minutes.
* Load balancing ensures great throughput and each pod is being utilized optimally.
* Minimal error rate observed of 0.02% and this time for the `Authentication` microservice requests.
* Overall, average-throughput drops down from an initial 70 req/sec to approximately 18 req/sec.


### Aggregate highlights for Response-time per microservice:
![Agg-response-times-5-120000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/120000-requests/Agg-response-times-5-120000-requests.png)

### All Response-times per microservice over time:
![Overall-response-times-5-120000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/120000-requests/Overall-response-times-5-120000-requests.png)

### Acceptable throughput and low error rate 👍 
![Capture](https://user-images.githubusercontent.com/32123572/156900209-9e383259-5cd8-4ddd-b46c-54d74e866c8d.PNG)



## Key-takeaways
* The system handles 6000 requests comfortably, when we have 5 replicas set up for each microservice.
* The requests aren't handled at the same time, rather there's some kind of sequential processing behavior.
* One potential improvement for throughput could be to exploit async-await functionality for concurrent requests at the `Gateway`.
* Slow throughput could be either due to the `kubeadm` load-balancer not routing requests efficiently, or the gateway causing a bottleneck.


## Load balancing in action 😃 
![image](https://user-images.githubusercontent.com/32123572/156899376-91c041da-8164-4f32-9834-90f695d078db.png)

> Note how the RAM usage for the `weather-reporter` (computation heavy microservice) is equally split over 5 replicas.