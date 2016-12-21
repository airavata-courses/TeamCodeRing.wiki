# Milestone 4: Asynchronous Services and Experiment Catalogs

## Team Members:
Nethra C Sashikar

Neha Bisht

Prashanth Kumar

Parth Patel

## Instructions Manual:
Here we have provided the details regarding the Milestone 4 and how to run and execute the micro-services on Mesos cluster. The jobs are submitted asynchronously to the Mesos computing cluster and user is able to monitor the progress of his job request. We have also listed the points regarding what tools and methods we have used for this Milestone.

This is a weather prediction application based on a micro-service architecture. There are 4 services:

Anemometer - The API gateway , a Ruby on Rails application. Rain Gauge - The Data Ingestor , a Python Flask application. Weather Ballon - The Storm Predictor , a Spark application. Satellite - The registry , a Node JS application (Under Construction).

## Objective:
In continuation with the project, this milestone focuses on running the services on the Mesos cluster and returning the results back to the users. 

## Steps to run :

Step 1:
Go to https://github.com/airavata-courses/TeamCodeRing and switch to Dockerization branch.
Edit the TestMilestone2 file and it would trigger the Travis CI.
Once the build is successful, docker service will be deployed in the EC2 instance.

URL to check if the build was successful:
http://ec2-35-163-4-3.us-west-2.compute.amazonaws.com

The below call gets triggered by the data ingestor app.This job submission is a single command which will run the clustering in mesos and put the result in redis.
**Storm Clustering Algorithm running on Mesos cluster. **
 
./bin/spark-submit \
--class src.main.scala.com.sga.stormclustering.StormClustering \
--master mesos://54.215.213.130 \
target/stormclustering-0.0.1-SNAPSHOT.jar      
http://noaa-nexrad-level2.s3.amazonaws.com/2010/02/11/KABR/KABR20100211_065128_V03.gz
 
 
Orchestrator and external access node:
ec2-35-166-177-93.us-west-2.compute.amazonaws.com
 
Application node 1:
ec2-35-161-229-183.us-west-2.compute.amazonaws.com
 
Application node 2:
ec2-52-15-149-191.us-east-2.compute.amazonaws.com
