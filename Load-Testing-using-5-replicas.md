# Specifications:
> Baseline 3 worker nodes of 16GB each assigned on `Jetstream`
> 5 replica-pods spawned for each microservice using `kubeadm`.

## I. Let's try first with 20,000 requests per microservice
* Regular load of 120,000 requests is handled well.
* Load balancing ensures great throughput and each pod is being utilized optimally.
* Minimal error rate observed of 0.02% and this time for the `Authentication` microservice requests.
* Overall, average-throughput is approximately 50 requests/second.

### Above-par throughput and low error rate 💯 
![Capture](https://user-images.githubusercontent.com/32123572/156895888-8af6650a-b540-4e95-8e7c-2147190a4bd5.PNG)



## II. Next, let's test at a higher load of 40,000 requests at a time.
* Regular load of 240,000 requests is handled well.
* Load balancing ensures great throughput and each pod is being utilized optimally.
* Minimal error rate observed of 0.02% and that too just for the `Registration` microservice requests that are Database-heavy operations.
* Overall, average-throughput is approximately 50 requests/second.

### Above-par throughput and low error rate 💯 
![Capture](https://user-images.githubusercontent.com/32123572/156898811-d888001e-5e2b-4fc5-a116-6ded1aa94be7.PNG)




### Key-takeaways
* The system handles 120,000 requests comfortably, when we have 5 replicas set up for each microservice.
* The requests aren't handled at the same time, rather there's some kind of sequential processing behavior.
* One potential improvement for throughput could be to exploit async-await functionality for concurrent requests at the `Gateway`.


### Load balancing in action 😎 
![image](https://user-images.githubusercontent.com/32123572/156899376-91c041da-8164-4f32-9834-90f695d078db.png)

> Note how the RAM usage for the `weather-reporter` (computation heavy microservice) is equally split over 5 replicas.