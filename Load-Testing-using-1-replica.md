# Specifications:
* Baseline 3 worker nodes of 16GB each assigned on `Jetstream`
* 1 replica-pod spawned for each microservice using `kubeadm`.

## I. Using 600 requests per microservice
* Regular sustained load of 1200 requests is handled well for a period of 30 minutes.
* Load balancing ensures great throughput and each pod is being utilized optimally.
* No error rate observed of 0%.
* Overall, average-throughput is approximately 15 req/sec.

### Aggregate highlights for Response-time per microservice:
![Agg-response-times-1-25000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/25000-requests/Agg-response-times-1-25000-requests.png)


### All Response-times per microservice over time
![Overall-response-times-1-25000-requests](https://github.com/airavata-courses/scapsulators/blob/development-kubernetes-feature/JMeter-Testing/Load-Testing/25000-requests/Overall-response-times-1-25000-requests.png)


### Acceptable throughput and low error rate 👍 
![Capture](https://user-images.githubusercontent.com/32123572/156902485-2ad40be4-e40c-46a5-83bc-423783a46ccf.PNG)



### Key-takeaways
* The system handles 1200 requests comfortably, when we have 1 replica set up for each microservice.
* The requests aren't handled at the same time, rather there's some kind of sequential processing behavior.
* One potential improvement for throughput could be to exploit async-await functionality for concurrent requests at the `Gateway`.

> Next up: Testing with 3 replicas ([Link](https://github.com/airavata-courses/scapsulators/wiki/Load-Testing-using-3-replicas))