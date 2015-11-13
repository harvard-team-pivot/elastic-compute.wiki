# CS-109 Final Project

## Title of your project proposal
Elastic Compute


## Team Name
Team Pivot

## Team Member 1's Github username
rjohnson42

## Team Member 2's Github username
skibum55

## Team Member 3's Github username
rickfarmer


## Background and Motivation
*Discuss your motivations and reasons for choosing this project, especially any background or research interests that may have influenced your decision.*

We are entering the age of the third platform in IT.  The way we run applications is changing rapidly and significantly.  

- Platform Zero -- Apps were run on mainframes, but they were too big and too expensive.
- Platform One -- Apps ran on commoditized computer hardware such as a PC, but this came with a high degree of waste.  CPUs, memory and disk remained underutilized as single apps sat relatively idle to provide excess capacity for workloads that never came.  
- Platform Two -- Computers were virtualized so that several would be able to run at once on one hardware computer.  This better used the CPU, memory, and disk of the inter-connected computers, thus creating a cloud of infrastructure resulting in much less waste.  

The third platform moves the focus to driving business value and improving applications, instead of the increasing cost and infrastructure.  We now virtualize applications into slices of CPU, memory, and disk of virtualized machines called containers. This process produces far less waste because the application containers can be spun-up or down in reaction to demand nearly instantly. We can scale applications to multiple nodes in places where capacity is available now, whether in Boston or Hong Kong.  To scale well, applications are being redesigned as microservices, little units of work providing well-defined services to the whole of the modern distributed application.  

The key element enabling this is capacity planning and load alerting for the container managed clusters.  Do we need to scale now?  If so, do we scale the app out because we need more resources to serve an avalanche of demand?  Or do we scale in, because Black Friday has passed and our retail app no longer needs to use so many resources?

Our project is motivated to reduce waste by "right-sizing" energy consumption by linking it more directly to demand.  Not many have seen the inside of a large Data Center, but these are colossal energy-hungry ventures on a scale that is difficult to appreciate without seeing one in person.  Everything in a data center is planned around watt usage. About half of the wattage goes to server load and most of the rest to cooling equipment.  If we can better predict and scale compute resource load more efficiently we have the opportunity to effect change globally at the 800 TWhr (Terawatt per hour) level and, perhaps, slow the projected rise in consumption by 2020 to 1,500 TWhr.

## Project Objectives
*What are the scientific and inferential goals for this project? What would you like to learn and accomplish? List the benefits.*

Our inferential goals are to understand how better to do capacity planning and alerting for microservice-based, container-managed clusters of compute resources.  We would like to learn what makes a good alert threshold, such that we can predictably recommend actions that will keep an application highly available under various demand scenarios ranging from low to high.  Effectively, we want to investigate the elasticity of supply and demand on compute resources so that we can make ongoing dynamic recommendations about the proper scale for a given set of inputs.

Benefits include:
- Learning what a low usage state is for applications and provide information on the scale (how many compute nodes) that should be set on a dynamic basis
- Reduction of energy usage by fitting the supply and demand more appropriately over time
- Elastic compute.  The ability to prescriptively maintain application availability with the minimum amount of compute resources

## What Data?
*From where and how are you collecting your data? Is the data publicly available? How big is it?*

We expect to collect data from deployments of Cloud Foundry, a container-based application platform that enables dynamic scaling and metric collection.  Ideally we will request the logging information from large production deployments of Cloud Foundry with data history spanning 30-90 days or greater.  Alert data for these systems will also be obtained from third party providers.  In the spirit of data bagging, we may also use data collected from large virtual machine metrics.  This is very similar in content, although not scale.  Data will be anonymized post collection and made public after project completion.

## Must-Have Features
*These are features or calculations without which you would consider your project to be a failure.*

Identifying which factors are most important to the service will be our first step.

While not completely identified initially, we expect that the utilization of the following will be of primary importance:
- CPU
- RAM

## Optional Features
*Those features or calculations which you consider would be nice to have, but not critical.*

While we intend to identify the factors of importance early in our discovery process.  We speculate that that the following features will be optional:
- Application RAM
- Application CPU
- Network related metrics
- CPU capacity entitlement
- CPU usage
- CPU idle summation
- Disk read/write
- Memory overhead
- IOPs

## Design Overview
*List the statistical and computational methods you plan to use. Are you planning to use AWS?*

We expect to use AWS as an element of computation. A nearest neighbor model will be used to identify services that are similar.  A secondary will be used to correlate services that exhibit similar patterns of usage.  This would then allow us to forecast based on historical data.  The combination of the models would then allow us to predict alerting patterns for new services.  Closing the loop, we could then dynamically adjust alert thresholds based on a real-time stream to an in-memory stream processor such as Spark.

## Verification
*How will you verify your project's results? In other words, how do you know that your project does well?*
We can verify our results by comparing historical alert data to the thresholds that we forecast based on a historical subset of our dataset.

## Visualization & Presentation
*How will you visualize and communicate your results in your video and website?*

We intend to build a story about the importance of understanding elastic compute and its impact on resources, business value, and cost.  We will drive our story through the website and our process book, the basis of which will be visualizations to support the findings and the goals of this project.  We expect our video to be story-driven including our visualizations in an attractive and compelling way, salted with interesting facts related to our research.  We would like to close with the open questions we have remaining about the potential of elastic compute and areas where there are remaining questions.

## Schedule / timeline
*Make sure that you plan your work so that you can avoid a big rush right before the final project deadline, and delegate different modules and responsibilities among your team members. Write this in terms of weekly deadlines.*

We will be using an agile process to build our timelines, responsibilities can be found in out Pivotal Tracker project at https://www.pivotaltracker.com/n/projects/1480380

## Team Member Contributions
*List the contributions each team member will make.*

We will be using an agile methodology to complete our project.  But, generally, we have the following team members anchoring the responsibilities to ensure the team delivers as a whole.

- Data (Sourcing, scraping method, cleanup, storage, compute infrastructure) - Sean?
- Exploratory Data Analysis (iPython notebook, python code, visualizations, statistical methods) - Robert?
- Final Analysis (summation, what was learned?, answered questions, unanswered questions) - Rick?
- Communication (repo, documentation, website, story to tell, presentation deck, video coordination) - Rick?

Please note that the anchor is in charge of ensuring the delivery of the above work product by marshaling team resources collaboratively -- not necessarily doing all the work themselves.
