* [Passing Parameters to CloudFormation Stacks with the AWS CLI and Powershell](https://aws.amazon.com/blogs/devops/passing-parameters-to-cloudformation-stacks-with-the-aws-cli-and-powershell/)
* [Cloudformation external parameter file do not support YAML file](https://github.com/aws/aws-cli/issues/2275), use [cfn-flip](https://github.com/awslabs/aws-cfn-template-flip) to do so, `aws cloudformation ... --parameters file://<(cfn-flip parameters.yml)`
* [How to Build a Serverless API with Amazon Web Services’ API Gateway](https://www.twilio.com/blog/2017/06/build-serverless-api-amazon-web-services-api-gateway.html)
* [Cloud Custodian Cleans Up Your Cloud Clutter](https://stelligent.com/2017/05/15/cloud-custodian-cleans-up-your-cloud-clutter/)
* [User Authentication For Web And iOS Apps With AWS Cognito (Part 1)](https://www.smashingmagazine.com/2017/08/user-authentication-web-ios-apps-aws-cognito-part-1/)
* [User Authentication For Web And iOS Apps With AWS Cognito (Part 2)](https://www.smashingmagazine.com/2017/09/user-authentication-web-ios-apps-aws-cognito-part-2/)
* [Introduction to AWS CloudWatch](https://medium.com/tensult/introduction-to-aws-cloudwatch-1231733fa9f5)
* [Set up an Edge-Optimized API Using the AWS SDK for Node.js](https://docs.aws.amazon.com/apigateway/latest/developerguide/create-api-using-awssdk.html) Go through creating a Rest API through API gateway step by step using Node.js and AWS JS SDK. Great example to understand AWS js sdk in general as well. 
* [AWS Global vs Regional vs AZ resources – Certification](https://jayendrapatil.com/aws-global-vs-regional-vs-az-resources/)



## Security

* [Video: Security groups: Deep dive](https://www.linkedin.com/learning/amazon-ec2-deep-dive/security-groups-deep-dive)

* [AWS Documentation: Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

* [AWS IAM Deep Dive. Chapter 3: Credential evaluation, Principals, Conditions, Policy variables](https://medium.com/@thomas.storm/aws-iam-deep-dive-chapter-3-credential-evaluation-principals-conditions-policy-variables-89b2026918e8)

* [AWS IAM Deep Dive. Chapter 4: Policy Evaluation Logic, Permission Boundaries, Identity Federation](https://medium.com/@thomas.storm/aws-iam-deep-dive-chapter-4-policy-evaluation-logic-permission-boundaries-identity-federation-5bbdcf726d74)
* [AWS IAM Policies in a Nutshell](https://start.jcolemorrison.com/aws-iam-policies-in-a-nutshell/)

* [AWS Policy Generator](https://awspolicygen.s3.amazonaws.com/policygen.html)


## AWS SDK

* [AWS SDK for Java 2.0 Developer Guide](https://docs.aws.amazon.com/sdk-for-java/v2/developer-guide/welcome.html)
* [AWS SDK for JavaScript Developer Guide](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/welcome.html)


## RDS

* [Synchronous Client: AmazonRDSClient](https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/rds/AmazonRDSClient.html)
* [Asynchronous Client: AmazonRDSAsyncClient](https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/rds/AmazonRDSAsyncClient.html)
* [Getting started with RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy-setup.html)
* [Use RDS Proxy with AWS Lambda and IAM authentication](https://mbio.medium.com/aws-lambda-rds-proxy-iam-authentication-538987146239)
* [Connecting your Java AWS Lambda to an RDS database and RDS Proxy](https://medium.com/i-love-my-local-farmer-engineering-blog/connecting-your-java-aws-lambda-to-an-rds-database-and-rds-proxy-4512a3ba1c3d)
* [Creating an RDS Proxy using Serverless Framework](https://montecha.com/blog/creating-an-rds-proxy-using-serverless-framework/)
* [Using Amazon RDS Proxy with AWS Lambda](https://aws.amazon.com/blogs/compute/using-amazon-rds-proxy-with-aws-lambda/)
* [Using IAM Authentication to Access Amazon RDS MySQL Databases from Python AWS Lambda Functions](https://blog.shikisoft.com/iam-auth-to-amazon-rds-from-aws-lambda-python/)


## Lambda 

* [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
* [Handling Redirects@Edge Part 1](https://aws.amazon.com/blogs/networking-and-content-delivery/handling-redirectsedge-part1/)
* [Strategies for implementing user authentication in serverless applications](https://serverless.com/blog/strategies-implementing-user-authentication-serverless-applications/)
* [Strategies for implementing user authentication in serverless applications](https://serverless.com/blog/strategies-implementing-user-authentication-serverless-applications/)
* [AWS Lambda Execution context in Java demystified](https://blog.ippon.tech/lambda-execution-context-demystified/)
* [Understanding Container Reuse in AWS Lambda](https://aws.amazon.com/blogs/compute/container-reuse-in-lambda/)
* [Java AWS Lambda using Spring Cloud Function](https://www.javacodemonk.com/java-aws-lambda-using-spring-cloud-function-7fa84cf6)
* [How to build HTTP REST APIs with AWS + Serverless Framework](https://coreviewsystems.com/how-to-build-http-rest-apis-with-aws-serverless-framework/)
* [Serverless Java container](https://github.com/awslabs/aws-serverless-java-container) The aws-serverless-java-container makes it easy to run Java applications written with frameworks such as Spring, Spring Boot, Apache Struts, Jersey, or Spark in AWS Lambda.
* [Spring Boot Rest API on AWS Lambda](https://medium.com/@anupam.ncsu/spring-boot-rest-api-on-aws-lambda-ca840e579d69)
* [Serverless Pitfalls: Issues With Running a Startup on AWS Lambda](https://medium.com/@emaildelivery/serverless-pitfalls-issues-you-may-encounter-running-a-start-up-on-aws-lambda-f242b404f41c)]
* [Automatically update instances in an Amazon ECS cluster using the AMI ID parameter](https://aws.amazon.com/blogs/compute/automatically-update-instances-in-an-amazon-ecs-cluster-using-the-ami-id-parameter/)
* [AWS LAMBDA USE CASES: 10 REASONS DEVS SHOULD USE LAMDAS](https://www.scalyr.com/blog/aws-lambda-use-cases/)
* [How to Use MongoDB Connection Pooling on AWS Lambda](https://scalegrid.io/blog/how-to-use-mongodb-connection-pooling-on-aws-lambda/) Even it is a connection pooling for MongoDB, the solution is applicable to other connection like API Gateway. And it is great to see a graph showing the improvement with some real data. 
* [AWS Sample: Processing a Kinesis Stream with Database Resources in a VPC](https://github.com/awsdocs/aws-lambda-developer-guide/tree/master/sample-apps/list-manager)
* [AWS Lambda: Features, Limitations and A Few Practical Examples](https://www.stratoscale.com/blog/cloud/aws-lambda-features-limitations-practical-examples/)
* [AWS Lambda’s Major Limitations](https://iamondemand.com/blog/aws-lambdas-major-limitations/)
* [Change to AWS Lambda Networking Reduces Cold Start Time for VPC Customers](https://www.infoq.com/news/2019/09/aws-lambda-vpc/)
* [Production Ready Serverless](https://homeschool.dev/class/production-ready-serverless/?source=monkblog)
* [AWS Toolkit for IntelliJ – Now generally available](https://aws.amazon.com/blogs/developer/aws-toolkit-for-intellij-now-generally-available/)
* [AWS Lambda layer in Java](https://medium.com/analytics-vidhya/aws-lambda-layer-in-java-ad67ce5d94b4) Great explanation over how to exclude Lambda layers from final jar using "provided" scope to reduce size. Unfortunately it does not provide a code repo. 
* [Working with AWS Lambda Layers](https://medium.com/@zeebaig/working-with-aws-lambda-layers-ddf5c91674d3) It has a great minimal example of how to create layer with running code. On the other side, it does not exclude Lambda layer from the final jar file which defeats the purpose of creating a layer. 
* [PROVISIONED CONCURRENCY - THE END OF COLD STARTS](https://lumigo.io/blog/provisioned-concurrency-the-end-of-cold-starts/)
* [New for AWS Lambda – Predictable start-up times with Provisioned Concurrency](https://aws.amazon.com/blogs/compute/new-for-aws-lambda-predictable-start-up-times-with-provisioned-concurrency/)
* [10 AWS Lambda Use Cases to Start Your Serverless Journey](https://www.simform.com/serverless-examples-aws-lambda-use-cases/)
* [aws-serverless-workshops](https://github.com/aws-samples/aws-serverless-workshops) Code and walkthrough labs to set up serverless applications for Wild Rydes workshops http://wildrydes.com
* [Using AWS Gateway API, can I access the cookies?](https://stackoverflow.com/questions/35572887/using-aws-gateway-api-can-i-access-the-cookies) Node.js example of accessing and creating of Cookies in aws lambda function. 

## Secrets

* [How To Store Your AWS Lambda Secrets](https://medium.com/better-programming/how-to-store-your-aws-lambda-secrets-cheaply-without-compromising-scalability-or-security-d3e8a250f12c)

## DynamoDB

* [WHY THE DYNAMODB ACCELERATOR (DAX) IS A BETTER CACHE](https://www1.amazonian.io/post/dynamodb-accelerator-dax-cache/) Contains good sequence diagrams over write-through of DAX and the other option for DynamoDB. 
* [Comparing DynamoDB and MongoDB](https://www.mongodb.com/compare/mongodb-dynamodb)
* [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide)
* [Amazon DynamoDB Accelerator (DAX): A Read-Through/Write-Through Cache for DynamoDB](https://aws.amazon.com/blogs/database/amazon-dynamodb-accelerator-dax-a-read-throughwrite-through-cache-for-dynamodb/)
* [Data modeling with DynamoDB](https://brewing.codes/posts/dynamo-data-modeling/)
* [How to Set Up a Local DynamoDB in a Docker Container](https://medium.com/better-programming/how-to-set-up-a-local-dynamodb-in-a-docker-container-and-perform-the-basic-putitem-getitem-38958237b968)
* [AMAZON DYNAMODB LABS](https://amazon-dynamodb-labs.com/)


## Elasticache
* [Caching Strategy with DynamoDB Streams, AWS Lambda and ElastiCache](https://medium.com/fernando-pereiro/caching-strategy-with-dynamodb-streams-aws-lambda-and-elasticache-2b309333cff9)
* [Introduction to Spring Data Redis](https://www.baeldung.com/spring-data-redis-tutorial)
* [Configure and Run a Docker Container for Redis and Use it for Python](https://medium.com/better-programming/dockerizing-and-pythonizing-redis-41b1340979de)

## Kinesis

* [Load CDC data from relational databases to Amazon Kinesis using Database Migration Service](https://aws.amazon.com/blogs/database/load-cdc-data-from-relational-databases-to-amazon-kinesis-using-database-migration-service/)
* [A deep-dive into lessons learned using Amazon Kinesis Streams at scale](https://read.acloud.guru/deep-dive-into-aws-kinesis-at-scale-2e131ffcfa08)
* [aws-serverless-workshops](https://github.com/aws-samples/aws-serverless-workshops) Code and walkthrough labs to set up serverless applications for Wild Rydes workshops http://wildrydes.com
* [Real-Time IoT Device Monitoring with Kinesis Data Analytics](https://aws.amazon.com/solutions/implementations/real-time-iot-device-monitoring-with-kinesis/)

## Cloudfront
* [How to Accelerate Your WordPress Site with Amazon CloudFront](https://aws.amazon.com/blogs/startups/how-to-accelerate-your-wordpress-site-with-amazon-cloudfront/)
* [HTTP Caching](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching)


## Load Balancer
* [Clients cannot connect to an Internet-facing load balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html#client-cannot-connect)
* [How do I connect a public-facing load balancer to EC2 instances that have private IP addresses?](https://aws.amazon.com/premiumsupport/knowledge-center/public-load-balancer-private-ec2/)

## CloudWatch/EventBridge/X-Ray
* [Capturing Custom, High-Resolution Metrics from Containers Using AWS Step Functions and AWS Lambda](https://aws.amazon.com/blogs/compute/capturing-custom-high-resolution-metrics-from-containers-using-aws-step-functions-and-aws-lambda/) How to use a serverless architecture (Step + Lambda) to publish multiple cloudwatch custom metric every 5 second. 
* [aws x-ray and lambda : the good, the bad and the ugly](https://theburningmonk.com/2017/06/aws-x-ray-and-lambda-the-good-the-bad-and-the-ugly/)
* [EVENTBRIDGE VS CLOUDWATCH EVENTS, KINESIS AND SNS](https://lumigo.io/blog/eventbridge-vs-cloudwatch-events-kinesis-and-sns/)