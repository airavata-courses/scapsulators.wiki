# [Custos](https://cwiki.apache.org/confluence/display/CUSTOS/Home): A Distributed Systems Case Study

1. We've deployed the Custos architecture on jetstream at [link](js-168-203.jetstream-cloud.org).

2. We created a wrapper Flask application based on the Custos [Python SDK](https://cwiki.apache.org/confluence/display/CUSTOS/PEARC21%3ACustos+SDK+Hands-On+Exercises).

3. Performed load testing of our deployed architecture using JMeter as part of the final assignment.

4. More on the deployment procedure [here.](https://github.com/airavata-courses/scapsulators/tree/custos-deployment-development)

# Implementation Details:

1. Our testing-strategy uses `REST` for synchronous requests, and may be limited by the capacity of the Flask application to handle large volume of requests.

2. The app has been containerized with a `gunicorn` wsgi server having 2 workers for better local load-balancing.

3. More on the app [here](https://github.com/airavata-courses/scapsulators/tree/project4-release).


# Operational Testing Strategy:

## 1. SPIKE TESTING PLAN

![SpikeTestPlan](https://user-images.githubusercontent.com/32123572/166574788-29de96f4-bc99-4059-a329-6dce3da41787.PNG)


## 2. AGGREGATE SERVICE RESPONSE TIMES

<img width="1033" alt="AggResponseTimesCustos" src="https://user-images.githubusercontent.com/32123572/166574818-160ab1c5-3663-4c70-89a0-afe76c5c5c8d.png">


## 3. LATENCY OVER TIME

<img width="800" alt="SpikeTestResponseTimesCustos" src="https://user-images.githubusercontent.com/32123572/166574909-dc7851e5-00c6-4da9-a80e-e3cec94653a8.png">
