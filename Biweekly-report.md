## Biggest challenges, risks and learning outcomes
### Week 1-2 (19.09.2018-03.10.2018)
#### Challenges
 - Installing all the dependencies for the scaffolding
 - Try to understand the new language typescript used within the frameworks express and angular
 - collecting the requirements
#### Risks

#### Learning outcomes
 - created first job portal by just renaming the variables from the todo list example. The todolist's are jobs and the todoitem's are skills for that job.
 - added first property description to the job
 - first list of requirements 

### Week 3-4 (03.10.2018-17.10.2018)
#### Challenges
 - needing frontend routing
 - needing login system to authenticate admins
   - problems with express-session and cors
 - enhance the development process by creating script to start different things
 - needing menu system
 - needing to register / changing password
 - needing difference between view and edit jobs
 - adding additional job properties
 - needing user management for administrator
 - administrator has to approve everything
#### Risks

#### Learning outcomes
 - a quite functional job portal, without a usable UI
 - knowing a little bit more about express-session
 - frontend with different pages

### Week 5-6 (17.10.2018-31.10.2018)
#### Challenges
 - needing search options for the joblist
 - jobs need to be online with old data while not approved by an admin
   - how to store 2 different version of an entry in the database?
 - creating a usable UI for our customer MIB
   - learned a lot about Material design
 - adding additional job properties
 - adding company
   - company name, logo are saved with user and not with job
 - adding usergroups to allow precise control how can see and do what
 - refactoring backend to clean up old stuff and allow easier extensions
 - cookie consent -> block login if user hasn't accepted
 - fixing to many bug...

#### Risks

#### Learning outcomes
 - database now contains JSON field with the unapproved changes, to allow 2 different version of a job being stored
 - learned quite a lot about our ORM Sequelize and how to add relations between the objects
 - learned how to handle the CORS problem correctly (from week 3-4) and not just by allowing everything


### Week 7-8 (31.10.2018-14.11.2018)
#### Challenges
 - fixing bugs
 - adding little details
 - adding centralized error message handling
 - adding form validation
 - adding pagination and sorting
#### Risks

#### Learning outcomes

### Week 9-10 (14.11.2018-28.11.2018)
#### Challenges
 - adding markdown to the job description
 - adding surprise feature
   - company logo search on bing image search
 - a lot of small UI changes and bug fixing
#### Risks

#### Learning outcomes
 - 

### Week 11-12 (28.11.2018-12.12.2018)
#### Challenges
* Get Protractor running for e2e testing
* Choose the right tool to present TypeScript documentation
* Don't work too much 😓 😅 
#### Risks
* At some point (before the deadline) you need to make a cut, and stop adding new feature in order to have enough time for bug fixing.
#### Learning outcomes
* Start early enough with fixing your final bugs and implementing changes, which resulted from the usability testing session.