## Biggest challenges, risks and learning outcomes
### Week 1-2 (19.09.2018-03.10.2018)
#### Challenges
 * understanding the new language, environment and frameworks
 * collecting the requirements
#### Risks
 * difficulties while collecting requirements, since it is hard to think 10 weeks ahead
#### Learning outcomes
 * understood nothing of the new language, environment and frameworks at the beginning, but now it starts to make sense

### Week 3-4 (03.10.2018-17.10.2018)
#### Challenges
 * need to extend the easy system with only one page and simple jobs to a more advanced system with multiple pages, login system, etc.
 * the requirement that an administrator has to approve everything
#### Risks
 * losing your head in all the requirements demanded by the client
#### Learning outcomes
 * use finished modules provided by the framework in general help a lot (don't reinvent the wheel)
 * don't spend too much time in a module that should run just "out of the box", but doesn't since our environment has some deadly mistakes it doesn't

### Week 5-6 (17.10.2018-31.10.2018)
#### Challenges
 * jobs need to be online with old data while changes aren't approved by an admin
 * creating a usable UI for our customer MIB with Material design
 * refactoring to clean up old unnecessary stuff
#### Risks
 * the wrong database system could handicap us for the rest of the project
#### Learning outcomes
 * the database now contains JSON field with the unapproved changes, to allow 2 different versions of a job being stored
 * learned quite a lot about our ORM Sequelize and how to add relations between the objects
 * learned how to handle the CORS problem correctly and not just by allowing everything

### Week 7-8 (31.10.2018-14.11.2018)
#### Challenges
 * standardize the error message / error handling
 * add pagination and sorting to create a useful page even with many jobs
#### Risks
 * error aren't understandable
#### Learning outcomes
 * angular has a nice piping system

### Week 9-10 (14.11.2018-28.11.2018)
#### Challenges
 * adding last features (markdown for job description and company logo search on Bing as surprise feature)
 * finding and fixing bugs
#### Risks
 * features could create additional bugs
#### Learning outcomes
 * learned how the Bing search API works
 * never talk about further ideas in front of the customer (reason for markdown)

### Week 11-12 (28.11.2018-12.12.2018)
#### Challenges
* Get Protractor running for e2e testing
* Choose the right tool to present TypeScript documentation
* Don't work too much 😓 😅 
#### Risks
* At some point (before the deadline) you need to make a cut, and stop adding new feature in order to have enough time for bug fixing.
#### Learning outcomes
* Start early enough with fixing your final bugs and implementing changes, which resulted from the usability testing session.