## References
* [Distributing your Application as an executable JAR file](https://introcs.cs.princeton.edu/java/85application/jar/jar.html)
* [Apache Maven Tutorial](https://www.baeldung.com/maven) Talk about how maven manages dependencies, build phases for java projects; it also talks about how multiple module projects works with dependencies centrally managed at the parent project. 
* [Use the Latest Version of a Dependency in Maven](https://www.baeldung.com/maven-dependency-latest-version) Talk about couple maven goals provided by versions-maven-plugin to update its dependencies to later versions. 
* [Using AWS Application Load Balancer and Network Load Balancer with EC2 Container Service](https://medium.com/containers-on-aws/using-aws-application-load-balancer-and-network-load-balancer-with-ec2-container-service-d0cb0b1d5ae5) How ALB works differently from classic load balancer by integrating closely with ECS and Docker containerization technology, in particular, how dynamic port support is configured and deployed in ECS. 
* [Docker on AWS: from containerization to orchestration](https://mherman.org/blog/docker-on-aws-from-containerization-to-orchestration/) How to set up ALB + ECS + Docker with a sample web application. 
* [How do I run a spring boot executable jar in a Production environment?](https://stackoverflow.com/questions/22886083/how-do-i-run-a-spring-boot-executable-jar-in-a-production-environment) Especially the second answer talks about how to create a docker image using Dockerfile, and run the image. When the docker image runs, it automatically starts the spring boot app through "java -jar". 
* [Jenkins on AWS](https://docs.aws.amazon.com/aws-technical-content/latest/jenkins-on-aws/jenkins-on-aws.html) Great resource on how to set up Jenkins on AWS (it has some AMI designed for it), and couple reference architecture to use Jenkins to perform CICD for ECS/Docker-based microservices and AWS lambda functions. 
* [Update your ECS container instances with no downtime](https://blog.osones.com/en/update-your-ecs-container-instances-with-no-downtime.html)
* [Getting Started — Docker on Mac Os X](https://medium.com/allenhwkim/getting-started-docker-on-mac-os-x-72c64670464a)
* [Project Moonshot - Our Path to Continuous Delivery](https://medium.com/social-tables-tech/project-moonshot-our-path-to-continuous-delivery-d892af9b4141) What it takes to go to continuous delivery - branching, testing, definition of done, and canary release. 
* [Deploying Angular/React Apps in AWS](https://codeburst.io/deploying-angular-react-apps-in-aws-ec55a4fb7446)
* [EC2 or S3 to host AngularJS app?](https://stackoverflow.com/questions/48186666/ec2-or-s3-to-host-angularjs-app)
* [Docker Compose](https://docs.docker.com/compose/) Running multiple containers simultaneously. 
* [Docker on macOS: Getting Started by raywenderlich.com](https://www.raywenderlich.com/9159-docker-on-macos-getting-started)
* [A Comprehensive Guide to Terraform](https://blog.gruntwork.io/a-comprehensive-guide-to-terraform-b3d32832baca) A series of articles on Terraform and its Input/Output/Modules features. Its first article [Why we use Terraform and not Chef, Puppet, Ansible, SaltStack, or CloudFormation)(https://blog.gruntwork.io/why-we-use-terraform-and-not-chef-puppet-ansible-saltstack-or-cloudformation-7989dad2865c) shares why Docker + a provisioning tool like Terraform shall replace Ansible/Chef/Puppet to create an immutable infrastructure. 

* [Setup a Container Cluster on AWS with Terraform Part 1-Provision a VPC](http://blog.shippable.com/create-a-container-cluster-using-terraform-with-aws-part-1)
* [Setup a Container Cluster on AWS with Terraform Part 2-Provision a CLUSTER](http://blog.shippable.com/setup-a-container-cluster-on-aws-with-terraform-part-2-provision-a-cluster)
* [Infrastructure as code: running microservices on AWS using Docker, Terraform, and ECS](https://www.ybrikman.com/writing/2016/03/31/infrastructure-as-code-microservices-aws-docker-terraform-ecs/)
* [Intro to deployment strategies: blue-green, canary, and more](https://dev.to/mostlyjason/intro-to-deployment-strategies-blue-green-canary-and-more-3a3)
* [Jenkins User Documentation Home](https://jenkins.io/doc/)
* [CI/CD Pipeline with Jenkins on AWS](https://medium.com/faun/ci-cd-pipeline-with-jenkins-and-aws-s3-c08a3656d381)
* [jenkinsci/pipeline-aws-plugin](https://github.com/jenkinsci/pipeline-aws-plugin)
* [CloudBees Core on modern cloud platforms administration guide](https://go.cloudbees.com/docs/cloudbees-core/cloud-admin-guide/reference/aws-cli/#aws-using-the-cli-in-workflow)
* [How-to guide to writing a javaagent](https://jrebel.com/rebellabs/how-to-inspect-classes-in-your-jvm/)
* [Building a Multi-region Serverless Application with Amazon API Gateway and AWS Lambda](https://aws.amazon.com/blogs/compute/building-a-multi-region-serverless-application-with-amazon-api-gateway-and-aws-lambda/)
* [Simple canary releases in AWS: how and why?](https://engineering.klarna.com/simple-canary-releases-in-aws-how-and-why-bf051a47fb3f) A great article on how to perform canary release using default AWS cloud formation and another proposed way using dual ASG which seems to be very insightful - containing many other references that are insightful, in particular, rolling updates provided by AWS natively. This applies to EC2 only. 
* [Six Strategies for Application Deployment](https://thenewstack.io/deployment-strategies/) Best article so far on how different deployment strategies and how they compare to each other with graphs. 
* [Upgrades Without Tears Part 2: A Step By Step Blue/Green Deployment on AWS](https://aws.amazon.com/blogs/startups/upgrades-without-tears-part-2-bluegreen-deployment-step-by-step-on-aws/) Traditional way of Blue/Green deployment or Canary deployment through Route 53 weighted routing and blue/green ELBs (one blue and one green). 
* [Blue/Green Deployments with Amazon Elastic Container Service](https://aws.amazon.com/blogs/compute/bluegreen-deployments-with-amazon-ecs/) Blue/green deployment through ALB and two different target groups. It is a great demo example of how to do Blue/Green deployment using ALB + ECS stack, though CodeBuild and CodePipeline. It also contains a Lambda function to flip the Blue/Green once it is tested. 
* [Amazon ECS Deployment Types by AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-types.html) See how to do rolling update and blue/green deployment(through CodeDeploy) for ECS. 
* [Splunk Alerts Manual](https://docs.splunk.com/Documentation/SplunkCloud/7.2.7/Alert/Aboutalerts)
* [Search commands > stats, chart, and timechart](https://www.splunk.com/blog/2018/12/10/search-commands-stats-chart-and-timechart.html)
* [Splunk Search Manual](https://docs.splunk.com/Documentation/Splunk/7.3.2/Search/GetstartedwithSearch)
* [Splunk regex tutorial | field extraction using regex](https://www.learnsplunk.com/splunk-regex-tutorial.html)
* [How to use rex command to extract fields in Splunk?](http://karunsubramanian.com/splunk/how-to-use-rex-command-to-extract-fields-in-splunk/)
* [Manage Your Docker Builds with JFROG CLI in 5 Easy Steps!](https://jfrog.com/blog/manage-your-docker-builds-with-jfrog-cli-in-5-easy-steps/)
* [Limitations of Credentials Masking](https://jenkins.io/blog/2019/02/21/credentials-masking/) How to workaround masking and how to avoid that. 
* [Git Tip of the Week: Tags](http://alblue.bandlem.com/2011/04/git-tip-of-week-tags.html)
* [How To Remove Docker Images, Containers, and Volumes](https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes)
* [Top ELB health and performance metrics](https://www.datadoghq.com/blog/top-elb-health-and-performance-metrics/)
Great articles (series of 3 articles) explaining each metrics for ELB and how to set up AWS and Datadog integration. 
* [DataDog/AWS integration](https://docs.datadoghq.com/integrations/amazon_web_services/?tab=allpermissions)
* [Deploy and Secure an Internet Facing Application with the Barracuda Web Application Firewall in Amazon Web Services](https://campus.barracuda.com/product/webapplicationfirewall/doc/70586316/deploy-and-secure-an-internet-facing-application-with-the-barracuda-web-application-firewall-in-amazon-web-services/)
* [Increment versions with the Maven Build Helper and the Versions Plugin](https://blog.codecentric.de/en/2015/04/increment-versions-maven-build-helper-versions-plugin/) Great and simple way to increase the version. 
* [Understanding Maven Version Numbers](https://docs.oracle.com/middleware/1212/core/MAVEN/maven_version.htm)
* [Jenkins.io: Using a Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/)
* [Accessing and dumping Jenkins credentials](https://codurance.com/2019/05/30/accessing-and-dumping-jenkins-credentials/)
* [Introducing Application Load Balancer – Unlocking and Optimizing Architectures](https://aws.amazon.com/blogs/devops/introducing-application-load-balancer-unlocking-and-optimizing-architectures/)
* [Continuous Integration / Continuous Delivery on AWS](https://blog.symphonia.io/continuous-integration-continuous-delivery-on-aws-9b0d9cfe2f76)
* [How do I trigger rolling updates when there are no changes to the launch configuration in AWS CloudFormation?](https://aws.amazon.com/premiumsupport/knowledge-center/cloudformation-rolling-updates-launch/) This article talks about how to trigger rolling update using traditional ELB+EC2+ASG. 
*[AWS CloudFormation: AutoScalingGroup immutable style deployments](https://bigm-and-pie.com/blog/autoscalinggroup-autoscalingreplacingupdate-vs-autoscalingrollingupdate/) Talked about the difference between AutoScalingRollingUpdate(replacing the older version by rolling out newer version using the same ASG though with a newer version of launch configuration) and AutoScalingReplacingUpdate(replacing the older version through a new ASG attached to the same load balancer). 

## Jenkins
* [Jenkins workflow environment variables causing a failure](https://stackoverflow.com/questions/34013854/jenkins-workflow-environment-variables-causing-a-failure)

## AMI Refresh

* [Automatically update instances in an Amazon ECS cluster using the AMI ID parameter](https://aws.amazon.com/blogs/compute/automatically-update-instances-in-an-amazon-ecs-cluster-using-the-ami-id-parameter/)

## Containerization
* [What is AWS Fargate? Amazon EC2 vs. Amazon Fargate](https://www.janbasktraining.com/blog/what-is-aws-fargate/)
* [Is Serverless The End Of Kubernetes?](https://towardsdatascience.com/kubernetes-serverless-differences-84699f370609)
* [What exactly is Kubernetes?](https://towardsdatascience.com/what-exactly-is-kubernetes-52c9f1c4990b)

## High Availability

## Deployment

* [CRE life lessons: What is a dark launch, and what does it do for me?](https://cloud.google.com/blog/products/gcp/cre-life-lessons-what-is-a-dark-launch-and-what-does-it-do-for-me)
* [Traffic Shadowing](https://www.getambassador.io/reference/shadowing/)
* [Deploying Machine Learning Models in Shadow Mode](https://christophergs.com/machine%20learning/2019/03/30/deploying-machine-learning-applications-in-shadow-mode/)
## Others

## Git

* [Removing sensitive data from a repository](https://help.github.com/en/enterprise/2.19/user/github/authenticating-to-github/removing-sensitive-data-from-a-repository)

* Git Tagging

#Create tag
git tag -d <tagname>
git tag -a <tagname> -m "<message>"
git tag

#Get version
export TAG="$(git describe --abbrev=0 --tags)"
export SHA="$(git rev-parse --short HEAD)"
export VERSION="${TAG:=noversion}-${SHA}"

