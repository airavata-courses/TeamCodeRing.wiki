#Team CodeRing - Milestone 2 OAuth, Containerization, Testing

##Team Members

Prashanth Kumar Murali (prmurali) <br />
Nethra C Sashikar (necsashi) <br />
Neha Bisht (nbisht7) <br />
Parth Patel (pp20) 

## OAuth
 Register to google OAuth 2 server as client, Authorization server provides client id and client secret key.
 This client Id is used to access the service for authorization.

 Branch name: OAuth 
 This branch uses google oauth2 for authentication along with an option to sign up with email.

## Load Tests
  We use Jmeter to run the load tests for our microservices.
  Our system did not break with the connection request upto 350. Our system had 25 virtual users spawning 20  connections.

## Containerization
  This branch has the docker compose script with all the configurations necessary for our application. (Hash Key:    https://github.com/airavata-courses/TeamCodeRing/commit/55f309c1db67e7816d3f75b17131204f81a1439a#diff-4e5e90c6228fd48698d074241c2ba760)

## Steps to Run

### Step I

1. Go to https://github.com/airavata-courses/TeamCodeRing and switch to Dockerization branch.
2. Edit and save the TestMilestone2 file and it would trigger the Travis CI.
3. Once the build is successful, docker service will be deployed in the EC2 instance.

### Step II

1. Sign up with email id and you should be able to login with the signed up credentials.<br />
   (OR)
2. Sign up with google OAuth should allow you to login to the application (click on the button **Sign in with Google** for this purpose).

Access the application with following URL <br />
http://ec2-35-166-177-93.us-west-2.compute.amazonaws.com/




 