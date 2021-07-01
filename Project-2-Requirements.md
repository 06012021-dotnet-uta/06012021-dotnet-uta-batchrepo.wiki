# Project 2 - Angular single-page application
# Arlington .NET / Mark Moore
## Begin: July 1, 2021 
## DUE: July 16, 2021

***

You and your team will brainstorm a unique idea for a website that offers a specific set services/functionality. This site will use a 3rd-Party API to enhance that website. Ideally, >80% of the functionality/features/offerings will be created/coded by you while <20% is implemented through a 3rd-Party API. For example, if you offer 5 features 1 of them would be provided by the external API while 4 would be unique to your site and not dependent on data supplied from the API. 
This project will have an Angular Front-End with a RESTful API Back-End. Your team will create both of these from scratch in either Visual Studio or Visual Studio Code. Your API will access the 3rd-Party API to offer some specific additional functionality. 
You will implement a CI/CD pipeline to build, test, and deploy your application (FE and BE) using an Azure DevOps Pipeline. You will run Static Code Analysis directly from you pipeline using SonarCloud.io. You will use an Azure Database to persist data. 
You will need to create a project proposal and submit it to your trainer for approval.

***
## ASP.NET Core REST service
* Have exception handling where appropriate
* Deploy to Azure App Service.
* Follow standard HTTP uniform interface.
* Create an architecture with separation of concerns between domain/business logic, data access, and API endpoints.
* Use the Repository Pattern and maintain data access in a separate Library Project within the same .sln.
* Have server-side and client-side validation.
* Support filtering or pagination.
* Utilize logging where appropriate.
* Must make use of an external API.
* (up to +5) Implement authentication and authorization with Auth0 or Okta. You may use the built in Identity Authorization template with VS for partial credit. 
* (+5) Implement HATEOAS
* (+5) Implement custom filters or exception handlers.

## Entity Framework Core
* Use a Code or Model-First approach.
* Use a Azure DB to manage application state.
* All DB/network access should be async.

## Azure Pipelines
* Use Azure Pipelines to implement CI/CD.
* Builds the application on PR-to-Main Trigger.
* Runs all unit tests.
  * publishes to SonarCloud.
  * Code coverage must be at least 65% for API, at least 50% for Angular app.
    * Reliability/Security/Maintainability must be scored at least a B.
    * (+5) Code Coverage on API >80% 
    * (+5) Code Coverage on Angular App >70% 

## Agile/Scrum processes
* Use a Kanban board (or equivalent) to track user stories across team efforts.
* Have Daily Team Standup meetings.

## Design proposal Requirements (in order):
* Email this document to me at mark.moore@revature.com
* Include names of all members of the team. Choose a team leader and note this here.
* Create a detailed sales description for the project.
* Describe a Minimum Viable Product (MVP).
* List and describe the 3rd-party API that you want to use and how you will use it.
* List a minimum of 5 user stories.
* List at least 3 stretch goals.
* Create and display (paste in) a User Interaction Model along with a link if you've designed it elsewhere.
  * https://boxesandarrows.com/interaction-modeling/
* Include a link to your Kanban Board (or equivalent).
* Include a link to the repo containing your application in the Batch Org.
* The database model must be at least as complicated as p1. (e.g. Number of tables, Entity-Relationship complexity) 
* Project functionality must be at least as complex as Project 1.
* The production version of your application must be in a repo in the Batch GitHub Organization.
* Your CI/CD pipeline must be triggered by the Batch organization repo.

## Proposal Submission Requirements:
* Name your public P2 repo by the convention 'P2_GroupName' (eg. P2_AirlineRatingsGroup).
* Also, email each new version of your proposal as a .doc or .docx to 'mark.moore@revature.com' for my record. 
* Name the document the same as your group number, your group Name with 'Proposal' appended, and proposal version number (eg. 'G2_AirlineRatingsGroupProposal_1', or 'G4_MakeYourMemeGroupProposal_3').
* Share the link to your online and editable version of your proposal so that I can make comments and suggestions. Share this link in the .doc version that you email me.
* Also include your project proposal doc(s) at the root of your p2 repo.