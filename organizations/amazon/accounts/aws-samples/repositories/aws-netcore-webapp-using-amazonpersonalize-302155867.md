# aws-samples/aws-netcore-webapp-using-amazonpersonalize

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-netcore-webapp-using-amazonpersonalize](https://github.com/aws-samples/aws-netcore-webapp-using-amazonpersonalize)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-netcore-webapp-using-amazonpersonalize/blob/main/README.md)
- README blob SHA: ec60d2836a717f6f613a51a3ecd9aa3894a7abd1
- README bytes captured: 16625
- README truncated at capture limit: False
- Repository ID: 302155867
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample web application for .NET developers that uses AWS, .NET Core, Amazon Personalize, and Amazon S3 to show how you can quickly and easily build a Movie Recommendations Engine.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T10:55:02+00:00

### Short excerpt (up to 300 words)

> Make note of the Make note of the See CONTRIBUTING for more

### README headings

- Movie Recommendations Engine using MovieLens Dataset, Amazon Personalize, .NET Core, and ASP.NET MVC
- Step 1: Download the MovieLens 25M Dataset from here
- Step 2: After you’ve downloaded the dataset, unpack it and locate the following files:
- Step 1: Rename the column headers in ratings.csv file as shown below
- Step 2: Rename the movies.csv to items.csv and change the column headers as shown below
- Step 1: Login to you aws management console using the link below:
- Step 2: Once you login to your aws management console, you will see something like this.
- Step 3: Under the All Services Section, under Storage, click on the service S3 to get into the AWS Amazon S3 Console
- Step 4: Create an S3 bucket with the prefixes as outlined below.
- Step 5: Now that you have an S3 bucket and the prefixes in place, upload the movie lens files from the previous task as below.
- Step 6: Set the bucket policy to allow the Amazon Personalize to access the S3 bucket as shown below.
- Task 4.1: In this task, we’ll configure Amazon Personalize
- Step 1: From the AWS Console, under the Machine Learning section, click on the Amazon Personalize service
- Step 2: Once you are in the Amazon Personalize console view, click the ‘Get started’ button as shown below.
- Step 3: Create a Dataset Group named **‘amzn-personalize-demo’** and click Next
- Step 4: Create the dataset for user interactions data with the following details. Refer to the screenshots below.
- Step 5: Next configure the job that will import the data from the S3 bucket with the following details. Refer to the screenshots below.
- Step 6: Similar to the previous steps, go ahead and create a Dataset for the Item type as shown below with these details
- Task 4.2: In this section, we’ll create 4 solutions to train and generate inferences for Personalized recommendations, Similar Movies, Most Popular Movies, and a solution to re-rank the most popular movies for a user.
- Step 1: From the Amazon Personalize console, click on the link Solutions and recipes as shown below
- Step 2: In the Solution and recipes click on the Create solution button
- Task 4.3: In this section, you will start creating Campaigns for the above solutions as below
- Step 1: Create a campaign for **demo-Similar-Items-SIMS** similar movies with the following details as shown below
- Step 2: Create a campaign for **demo-personal-recommendations** with the defaults for Campaign configuration following details as shown below
- Step 3: Create a campaign for **demo-personal-ranking** with the following details as shown below
- Step 4: Create a campaign for **demo-Similar-Items-Most-Popular** with the following details as shown below
- Task 4.4: In this section, we’ll create an Event Tracker to capture the user’s click stream events which will be used to generate real-time recommendations
- Step 1: From the Amazon Personalize console, click on the Event Tracker as shown below
- Step 2: Click the Create event tacker button and configure it as shown below
- Step 3: Once the event tracker is created, click the **movie-click-tracker** item on the console to view the details as shown below

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Step 2: Read about the api usage in detail here: <http://www.omdbapi.com/>

> Make note of the

### Getting started and usage: Step 2: Read about the api usage in detail here: <http://www.omdbapi.com/>

> Make note of the

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 66,918 |
| HTML | 14,822 |
| CSS | 830 |
| JavaScript | 225 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- AWS.Samples.Amazon.Personalize.Demo.sln (capture: captured)
- AWS.Samples.Amazon.Personalize.Demo/AWS.Samples.Amazon.Personalize.Demo.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-02-04T22:08:45Z
- Last pushed: 2022-12-08T13:33:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-netcore-webapp-using-amazonpersonalize)
- [README](https://github.com/aws-samples/aws-netcore-webapp-using-amazonpersonalize/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-netcore-webapp-using-amazonpersonalize/issues)
- [Releases](https://github.com/aws-samples/aws-netcore-webapp-using-amazonpersonalize/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
