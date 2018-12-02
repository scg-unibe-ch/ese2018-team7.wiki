## General requirements
### Actors
- employer
- employees searching for a new job -> students
- administrator/moderator
- search engine?
### Stakeholders
- job-portal-customer-company, e.g. our customer
- employer
- employees searching for a new job -> students
- administrator/moderator
### Use cases
- View section below [Use case diagram](#uml-use-case-diagram)
### scenarios
- employee
    - view published job postings
    - search the job list using keywords
    - apply a filter to the job list
- employer
    - log in
    - create a new job offer
    - delete a job offer
    - manage and edit job a job offer
- administrator/moderator
    - log in
    - approve new employer accounts
    - reset password of employer accounts
    - create additional administrator accounts
    - approve new job offers
    - approve edited job offers
    - edit job offers
    - delete job offers
### non-functional requirements
- use Angular and Express as our main technology
- material design guidelines /clean ui
- deploy to heroku
- "as easy to use as possible"
### job properties
- title
- company name
- place of work
- start of work
- temprorary or unlimited contract
- contract duration (if limited)
- slider for workload
- job description
- required skills
- company/hr contact information
- start/end of publication (optional)

### UML Use case diagram
![Use case diagram](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/use-case_v2.png)

### User permissions
![User permissions](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/user_permissions_v1.jpg)

## Milestone 1
- Get to know and learn the technologies
- CRUD (Create Read Update Delete) operations for job postings: your team must create the first feature for your project where job postings can be created, updated, viewed and deleted. Each job posting will have a job id, title, description, and necessary skills. Be innovative to add any extra properties to a job posting.
- Deployment: deploy your application to Heroku.

Once you are done with these requirements, we expect to see as deliverables a git tag for milestone 1, some kind of requirements specification for what you have done (SRS, user stories, use cases, scenarios etc.), and working software with job postings (CRUD operations).

## Milestone 2
- CRUD operations for account creation + Authentication + Authorisation
- Job postings are public
- Students do not need to register
- Every job posting has to be approved by an admin

## Milestone 3
- Search and filter the job postings
- A surprise feature to be implemented by students- implement anything that you think is cool and helpful for the app, surprise the assistants and the jury