## Open-ETL
### What is Open-ETL(Extract, Transform, Load)?
Open source architecture and implementations that can be used to learn about setting up backend services and data engineering tools that will help us process data and solve analysis problems.
### What are we Building?
A data pipeline that will extract, transform and load, raw data from large inputs. The data will be sourced from open and scientific data sets. 

The data pipeline will interact with our own backend REST API service. The backend REST API API will be a golang microservice that'll store our data in a relational database. This service will be useful when we need to generate dashboards and reports for analysis.

![An example of the reports and visualizations that it will generate](https://user-images.githubusercontent.com/20761091/192424923-5304a7fa-6b83-4a7a-a5d8-c3c9da99458f.png)

*An example of the reports and visualizations that it will generate*

We'll implement useful architectural patterns and utilize open source tools for building common data processing and analysis solutions.

All implementations will come with working docker-compose configurations, code and documentation. There will be an emphasis on using open source tools when possible or we will suggest open source alternatives when we are working with a specific platform(like AWS lambda).

#### What are the different solutions we will build?

![A simple diagram of the architecture](https://user-images.githubusercontent.com/20761091/192424849-ad33da62-723d-408d-b711-7ac5f1822ad1.png)

*A simple diagram of the architecture*

We'll create three different implementations for our data pipeline that will handle data processing and interacting with our golang backend service.
- An open source data streaming service tool called [Benthos](https://www.benthos.dev/docs/about)
- A golang queue-worker and micro-service for handling queue messages that we deploy to a workload and container orchestrator called [Nomad](https://www.nomadproject.io/)
- We will process messages from a queue with a golang [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) function. Lambda is a popular AWS serverless "functions as a service" platform.

### What data are we processing and doing analysis on?
For solving the data analysis problem, we'll utilize open data sets from the [OSF](https://osf.io/)(Open Science Foundation) and scientific measurements from the [IPIP](https://ipip.ori.org/)(International Personality Item Pool) to perform analysis on personality traits. We’ll be able to answer questions like:
- What is my personality like according to the 5 factor model?
- What percentile am I in each personality trait compared to other people?
- What is the mean, median and mode for each trait in our data set?

We will be processing personality test results from over 300,000 people collected from across the globe. Our backend service will also have an API for getting inputs from users and giving them scores on-demand.