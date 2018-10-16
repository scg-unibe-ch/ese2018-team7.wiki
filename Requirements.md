### General requirements
#### Actors
- employer
- employees searching for a new job -> students
- administrator/moderator
- search engine?
#### Stakeholders
- job-portal-customer-company, e.g. our customer
- employer
- employees searching for a new job -> students
- administrator/moderator
#### Use cases
- View section below [Use case diagram](#uml-use-case-diagram)
#### scenarios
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
#### non-functional requirements
- use Angular and Express as our main technology
- material design guidelines /clean ui
- deploy to heroku
- "as easy to use as possible"
#### job properties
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
![Use case diagram](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/use-case_v1.png)