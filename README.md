
## Hi there 👋 welcome to my journey
### 2026
#### November   
<details>
  <summary>⏳ Password Manager</summary>

```markdown
creating simple password manager using
rust with axum as backend, 
nextjs, react, tailwind & postgres for frontend
wxt for browser extension
maybe react native for mobile
```
</details>
<details>
<summary>🖥️ CI/CD Automation with AWS Services</summary>

```markdown
I am building an automated CI/CD pipeline using AWS services. 
Once set up, every change or commit pushed to the prod branch will trigger the CI/CD workflow. 
If the pipeline succeeds, the production URL will serve traffic from a new instance built from the latest commit.

High-Level CI/CD Workflow
1. Push a commit to AWS CodeCommit.
2. Amazon EventBridge detects the change on the prod branch.
3. EventBridge triggers AWS CodePipeline to start the CI/CD process.
4. CodePipeline invokes AWS CodeBuild to build a new Docker image from the latest changes.
5. CodeBuild pushes the image to Amazon ECR.
6. CodePipeline invokes AWS CodeDeploy to run the deployment.
7. Deployment runs on Amazon ECS using a blue/green deployment strategy.
8. ECS launches EC2 instances according to the configured parameters.
9. The new version is provisioned in the green target group.
10. The load balancer gradually shifts traffic from the blue target group to green.
11. All traffic is routed to the new system (in green).
12. Once everything runs smoothly, the old system in the blue target group is terminated.

AWS Services & Components Used
* CloudFormation (Infrastructure as Code)
* Systems Manager Parameter Store (configuration and secrets management)
* IAM (roles and permissions)
* CodeCommit (Git repository)
* EventBridge (event-driven triggers)
* CodePipeline (CI/CD orchestration)
* CodeBuild (Docker image build)
* ECR (container image registry)
* Step Functions (workflow orchestration, if used alongside/within the pipeline)
* ECS (container orchestration, running on EC2)
* S3 (pipeline artifacts and storage)
* ALB (Application Load Balancer)
* Route 53 (DNS routing to the production endpoint)
* CodeDeploy (blue/green deployment automation)
* Source code (application codebase and build/deployment specs)
```
[Youtube](https://www.youtube.com/watch?v=lwU25eQ6OKs)
</details>

<details>
<summary>🚀 RAG</summary>

```markdown
Build a Simple RAG System
Tech Stack: Qdrant, Next.js, DeepSeek LLM
Workflow:
1. Users can upload a PDF file.
2. Next.js processes the uploaded document.
3. DeepSeek LLM parses and splits the document into smaller chunks.
4. Each chunk is embedded and stored in a Qdrant collection.
5. Once processing is complete, users can query the RAG system, and it will generate answers strictly based on the indexed data.
```
[Demo](https://street-food-seven.vercel.app/manager/rag-catalog/sf-collections-main)
 <details>
 <summary>Screenshoot</summary>

 ![Alt Text](https://github.com/wiwitadityasaputra/wiwitadityasaputra/blob/main/images/rag-01.png)
 </details>
</details>

#### October   
<details>
<summary>🚀 AI Assistant using one Agent</summary>

```markdown
Just very simple way to implement llm api
User will sending request to CS-Agent
CS-Agent will find cache first
if not exist then call llm api
i had put long instructions to make it works as expected    
```
[live v1](https://street-food-seven.vercel.app/menu?chatVersion=v1)
 <details>
 <summary>Screenshoot</summary>

 ![Alt Text](https://github.com/wiwitadityasaputra/wiwitadityasaputra/blob/main/images/sf-chat-v1.png)
 </details>
</details>

<details>
<summary>🚀 AI Assistant using multiple Agent</summary>

```markdown
User requests are received by the CS-Agent,   
which acts as a central hub to route messages to specialized agents:   
Waiters-Agent, Navigation-Agent, CulinaryAdvisor-Agent, and Rhetorician-Agent.   
   
Each agent handles a specific task.   
If a task requires further action, the agent routes the message back to the CS-Agent,   
which will then forward it to an unexecuted agent to continue processing.
```
[live v2](https://street-food-seven.vercel.app/menu?chatVersion=v2)
 <details>
 <summary>Screenshoot</summary>

 ![Alt Text](https://raw.githubusercontent.com/wiwitadityasaputra/wiwitadityasaputra/refs/heads/main/images/sf-chat-v2.png)
 </details>
 </details>
</details>

#### September
<details>
<summary> 🚀 Create city-guru project</summary>
 
```markdown
city-guru is like mini geoguessr
pick your favorite country/city then slide-show will appear
and you should try to guess the location! (through google map)
```
[live](https://city-guru.vercel.app)
</details>

<details>
<summary> ❌ AWS Certified Developer</summary>

```markdown
I did the exam in early oct actually but i studied & practice in the hole september
yup, i fail in this exam my scored is 70% out of the 72% minimum requirement
i feel like i just need 2-3 correct answer to pass it
but yeah, fail is fail
```

##### Study
I watched the 16hours video from Andrew Brown [part1](https://www.youtube.com/watch?v=RrKRN9zRBWs&t=53s) & [part2](https://www.youtube.com/watch?v=eCopK1RoyFM)   
and also try my self his follow along material, that was great   

##### Practice
I practice a lot of things that i didn't understand before like elastic beanstalk, ecs, stepfunctions, cloudformation & codepipeline
i'm also able to make blue/green deployment, here is thing i did
* Prepare every needed things on cloudformation template   
  1. Parameter Store   
     paramter store is like your env var, api-key, db connection, versioning number & etc...
  2. Resources   
     my prebuild aws services like role, codecommit, ecr, ecs, taskdefinition, codepipeline & stepfunctions   
     i put everthing [here](https://github.com/wiwitadityasaputra/street-food/commit/0f429c8fdd9981395f963fb175715dcf6b6b2d51)
  3. Rules
* blue/green deployment   
  after succesfully deploy cloudformation.yaml‎ to cloudformation service   
  i will have 3 stepfunctions:    
  1. init services (run one time only)   
  2. for build image   
  3. for deployment    
  
  ###### initialization steps   
  first of all i need to run step function no 1 to make sure some services is available   
  such as: vpc, subnet, loadbalancer, security groups (need 2 for blue/green), security gropus inbound traffict role, task-definition, loadbalancer http/https listener, ecs service and route53    
  ###### build steps   
  usually we manage project repository on github because everybody familiar with github ui   
  when we are ready to deploy new changes, i should push my latest changes to   
  codecommit branch prod and then event bridge will know we have codecommit changes  
  and run step functions no 2   
  stepfunction will tell codepipeline to do deployment by running codebuild then codedepoy  
  in codebuiold we will build the docker image and push to ecr and update the paramter store   
  because we need to know where is the latest image   
  after successfully push new image     
  ###### deployment steps   
  before running codedeploy codepipeline will trigger Approval first  
  (i should use sns here to inform user about new deployment)    
  need human confirmation for deployment   
  let assume we got approve then we can deploy   
  we will run stepfunctions no 3   
  get the latest image from paramter store   
  register new task definition   
  create deployment group if not exist
  start blue/green deployment
  and will deregister/stop old task after some time    
  in case bad things happen before old task removed, i should manually change the load balancer target groups
  
##### Exercise
lets back to my aws developer examp progress   
i also bought practice exam from tutorialdojo   
its hard from begining but when i start study, understand the reason whay the answer is correct or wrong then i got pass of all exams preps   
i was confident enough to start the real exam   
then fail hehe
</details>


#### August
<details>
 <summary>
  ✅ AWS Certified Cloud Practitioner 
  </summary>

```markdown
AWS Certified Cloud Practitioner is like basic knowledge about aws services
basically itss just full of theory
i did watching the full video on skillbuilder.aws is really helpfull
and also try dump examp from some sites like: https://www.cloudcertprep.io & https://kananinirav.com
```
[my certificate](https://www.credly.com/badges/6ade8bfe-8701-4481-9d31-04092b49673b/public_url)
</details>

<details>
  <summary>
    🚀 Create street-food project 
  </summary>
  
```markdown
street-food is simple CRUD app 
stacks: NextJS, ReactJS, bootstrap css & postgres
nothing special, ai could do better for sure, hehe
```
[repo](https://github.com/wiwitadityasaputra/street-food) [live](https://street-food-seven.vercel.app)
</details>

#### 2015 August - 2026 August ![Markdown Logo](https://raw.githubusercontent.com/wiwitadityasaputra/wiwitadityasaputra/refs/heads/main/images/aol-03.jpg)        
<details>
 <summary>
  wonderful
 </summary>

```markdown
11 years is a very long time, i still can't belive its just happen
thanks god this is my destiny
i remember 2015 i only have enthusiasm and a little experience   
i meat amazing people that which made me who I am today
special thanks for Jagadeesh Aluri who has gave me this precious opportunity   
```
with aol i had manage & build a lot of things here is the biggest apps:
1. obick.js   
```markdown
obick stand for obi checkout script
aol create own payment method management them self
obick will make sure user very secure input their credit card (similar to stripe)
```
2. mail.aol.com
```markdown
as you can see aol mail & yahoo mail are same thing   
i help some crete & manage some features there
and also meet yahoo great enginer
```
3. mcare
```markdown
when client using aol payment services client also able to manage their users   
mcare will help client to manage products, users, promo, payment method, subscriptions and etc
```
4. demo app
```markdown
aol have tons of microservice to manage their subscription services   
demo app will help client who want to use it   
similar to swagger but its more specific apis & better examples
```
5. myaccount.aol.com
```markdown
i'm helping migration from backbone to react
```

6. and more

</details>






