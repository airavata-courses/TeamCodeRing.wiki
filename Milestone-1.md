# TeamCodeRing

Team Members Nethra C Sashikar Neha Bisht Prashath Kumar Murali Parth Patel

## Weather Prediction Application

This is a weather prediction application based on a micro-service architecture. There are 4 services:

Anemometer - The API gateway , a Ruby on Rails application
Rain Gauge - The Data Ingestor , a Python Flask application
Weather Ballon - The Storm Predictor , a Spark application
Satellite - The registry , a Node JS application (Under Construction)
The data is stored in Mysql Database and Redis is used for persistence storage. The registry solely revolves around the Redis and every application writes identifyable keys to redis as and when their work is done.

## Application Workflow

The UI for all is present in the anemometer app. But the actual processing takes place in the microservices. The app takes in a station and a time for processing data and passes it on to the data ingestor application which forms the URL and fetches data. This is then passed on the storm prediction and clustering app which will predict the storm based on the data. The result will then be posted to redis from which the gateway can pick up and present it to the user. In every application, the step completion is recorded in the redis with a unique identifier. The registry simply pulls in the keys, segregates based on the identifiers and will be able to present the status. Currently the data ingestor and API gateway are fully connected and functional. The storm predictor is available but not connected. The redis has not been used as the registry has not been built. The app can form the data url with User authentication based on Authlogic.

# Anemometer

The rails backend providing the API endpoints to the weather predicting app

## Development Setup

Make sure you have ruby version ruby 2.2.4p230 installed and rails version 4.2.6.

Check the database.yml for correct database credentials.

Run bundle install Run rake db:create Run rake db:migrate Run rails s to start the server

visit http://localhost:3000 to view.

## Continuous Integration and Deployment

This app has a Travis CI integration for Continuous Integration and Continuous Deployment. Travis CI just installs the needed dependencies and runs test scripts. Integration tests are in RSpec and Unit tests are in selenium. Once a feature has been completed and merged to master, the Travis CI runs the script and does a cap production deploy which deploys the code in production. Capistrano pulls in the latest version of code and places it in the "current" folder inside the server. The server is interfaced with nginx.

## Contents

This app contains the API and the UI interfaces. All the UI is based on Bootstrap, jQuery and CSS3 with SCSS translation.

# Rain Gauge

This is a Python Flask application which serves as the Data Ingestor service. Its use is limited to getting the parameters from the API and forming the data URL. This then passes on the data to the storm prediction service and writes a new key to the registry.

## Development Setup

Install Flask in your local machine. Follow: http://flask.pocoo.org/docs/0.11/installation/ and inside the repository follow these commands:

export FLASK_APP=application.py flask run

This should run flask in http://localhost:5000/

## Setup in EC2

Currently the EC2 instance has flask installed and ready to use. We use the "gunicorn" as the server to interface with nginx.

To deploy a new version simply git pull inside the repository and run sudo netstat -nlp | grep :80. Note the process id and do kill -p <process_id> then run gunicorn application:app -b localhost:8000. Do a sudo service nginx restart to restart the nginx service. Your new version of code is deployed now.

# Weather Balloon: Spark Application for predicting weather.

## Setting Up Spark Cluster
Running Spark on EC2 1. Install Spark on your local. 2. For Spark, pre-install Java.

## Next steps: 
1. Create an Amazon EC2 keypair. 
2. Before using spark-ec2 script, set the environment variables: AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY to Amazon EC2 access key ID and secret access key. <<<<<<< HEAD 
3. Then run the below commands : cd to the spark folder, inside spark folder go to ec2 directory and then run below command. ./spark-ec2 --key-pair=[keypair] --identity-file=[key-file] -t m1.small --copy-aws-credentials --region=[ec2-region] --zone=[ec2-zone] launch [cluster-name] ** Please note above command should not be run again , this is one time activity. 
4. Our spark cluster can be found at: http://ec2-52-25-140-32.us-west-2.compute.amazonaws.com:8080/

## Other operations possible on Spark Cluster
1. Logging in to the existing cluster: ./spark-ec2 --key-pair=[keypair] --identity-file=[key-file] -t m1.small --copy-aws-credentials --region=[ec2-region] --zone=[ec2-zone] login [cluster-name] 
2. Destroying the existing cluster: ./spark-ec2 --key-pair=[keypair] --identity-file=[key-file] -t m1.small --copy-aws-credentials --region=[ec2-region] --zone=[ec2-zone] destroy [cluster-name]

## Post Cluster Setup: 
(i) Login to the cluster 
(ii) Sudo to Deploy user by below command : su deploy 
(iii) Since our Spark cluster is already set up and running. We have two folders named : basic_spark and predict_weather which we will be using in future to run the storm detecting algorithm and will be reading the input data from amazon s3 bucket. 
### Commands to execute: 
1. cd basic_spark 2. ../spark/bin/spark-submit --class src.main.scala.com.sga.sparkhello.SparkHello --master local target/sparkhello-0.0.1-SNAPSHOT.jar TestString // This is the program which accepts the string and prints it 10 times. //This is dummy program for now, to test that Spark is running and that we are able to read from a file system as an(file is passed as an argument to the code). Later, this code will be modified to read and write to S3 buckets.

cd predict_weather
../spark/bin/spark-submit --class src.main.scala.com.sga.sparkwordcount.SparkWordCount --master local target/sparkwordcount-0.0.1-SNAPSHOT.jar inputfile.txt 2 //This is simple word count example to test whether we are able to read/write from local/hdfs and write to local/hdfs. **Later, this code will be modified to do the storm prediction.
***Please note that below are one time activity, we don’t need to launch the cluster every time, just use login to existing cluster.

Then run the command :
./spark-ec2 -k -i -s launch
Once the cluster is launched it can be found at : http://localhost:8080
• Cluster configurations: 1. Using the existing cluster: ./spark-ec2 -k -i -s login 2. Destroying the cluster: ./spark-ec2 -k -i -s destroy

• Post Cluster Setup: (i) Login to the cluster (ii) Sudo to Deploy user : command – su deploy (iii) Spark cluster is already set up and two folders are present which have the code for storm detecting algorithms in Spark. • Commands to execute: 1. cd basic_spark 2. ../spark/bin/spark-submit --class src.main.scala.com.cloudera.sparkhello.SparkHello --master local target/sparkhello-0.0.1-SNAPSHOT.jar TestString // This is the program which accepts the string and prints it 10 times. Later, this code will be modified to read and write to S3 buckets.

Cd predict_weather
../spark/bin/spark-submit --class src.main.scala.com.cloudera.sparkwordcount.SparkWordCount --master local target/sparkwordcount-0.0.1-SNAPSHOT.jar inputfile.txt 2 This is simple word count example to test whether we are able to read/write from local/hdfs and write to local/hdfs. Please note that below are one time activity, we don’t need to launch the cluster every time, just use login to existing cluster.