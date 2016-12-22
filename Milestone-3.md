# Team CodeRing - Project Milestone 3: Fault tolerance, Load Balancing, Continuous upgrades without downtime.

## Team Members:
Nethra C Sashikar

Neha Bisht

Prashanth Kumar

Parth Patel

**Instructions Manual:**
Here we have provided the details regarding the Milestone 3 and how to run and execute the micro-services on EC2. We have also listed the points regarding what tools and methods we have used for this Milestone.

This is a weather prediction application based on a micro-service architecture. There are 4 services:

Anemometer - The API gateway , a Ruby on Rails application.
Rain Gauge - The Data Ingestor , a Python Flask application.
Weather Ballon - The Storm Predictor , a Spark application.
Satellite - The registry , a Node JS application (Under Construction).

## Load Balancing : Nginx

## Objective:
In continuation with the project, this milestone focuses on making the services fault tolerant such that if service breaks, the request will be passed to other replicated service on different instance on basis of load on the instances and upgrading a service will not give any downtime. Load balancing is done in such a way that request will be passed to the instance with less load. This ensures that the services will be more robust to the number of requests at any particular time.

## Containerization : 
This branch has the docker compose script with all the configurations necessary for our application. 
Load balancing with nginx (Hash Key: https://github.com/airavata-courses/TeamCodeRing/commit/f78e2b7be35b42ff224964ff00e0dbf3a4998269).

##Steps to run micro-services in this milestone -

**Step 1:**
Go to https://github.com/airavata-courses/TeamCodeRing and switch to Dockerization branch.
Edit the TestMilestone2 file and it would trigger the Travis CI.
Once the build is successful, docker service will be deployed in the EC2 instance.
Also, to test fault tolerance, you can shut down any one of the application nodes and the app would still be accessible in the given url.

URL to check if the build was successful:
http://ec2-35-166-177-93.us-west-2.compute.amazonaws.com

## Capacity Test Results: 
Our system can with stand upto 1032 connections, from 40 virtual users and with each user spawning 25 connections.​


**Orchestrator and external access node:**
ec2-35-166-177-93.us-west-2.compute.amazonaws.com

**Application node 1:**
ec2-35-161-229-183.us-west-2.compute.amazonaws.com

**Application node 2:**
ec2-52-15-149-191.us-east-2.compute.amazonaws.com
