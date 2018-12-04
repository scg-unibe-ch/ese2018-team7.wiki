## Biggest challenges, risks and learning outcomes
### Week 1-2 (19.09.2018-03.10.2018)
#### Challenges
 * understanding the new technology stack, language, environment and frameworks 😩 
 * collecting the requirements
#### Risks
 * difficulties while collecting requirements, since it is hard to think 10 weeks ahead
#### Learning outcomes
 * understood nothing of the new language, environment and frameworks at the beginning, but now it starts to make sense 💡 

### Week 3-4 (03.10.2018-17.10.2018)
#### Challenges
 * we need to extend the easy system with only one page and simple jobs to a more advanced system with multiple pages, login system, etc.
 * the requirement that an administrator has to approve everything
#### Risks
 * losing your head in all the requirements demanded by the client 😓 
#### Learning outcomes
 * use finished modules provided by the framework in general helps a lot (you don't have to reinvent the wheel)
 * don't spend too much time in a module that should run just "out of the box", but doesn't, due to our environment having some deadly mistakes in it

### Week 5-6 (17.10.2018-31.10.2018)
#### Challenges
 * jobs need to be online with old (last approved) data, as long as new changes aren't approved by an admin
 * creating a usable UI for our customer MIB with Material design
 * refactoring to clean up old unnecessary stuff
#### Risks
 * the wrong database system could handicap us for the rest of the project
#### Learning outcomes
 * the database now contains a JSON field with the unapproved changes, to allow 2 different versions of a job being stored
 * learned quite a lot about our ORM Sequelize and how to add relations between the objects
 * learned how to handle the CORS problem correctly and not just by allowing everything 😬 

### Week 7-8 (31.10.2018-14.11.2018)
#### Challenges
 * standardise the error message/error handling
 * add pagination and sorting to create a useful page even with many jobs
 * implement proper material design dialogs
#### Risks
 * errors are sometimes very hard to understand or not understandable at all
#### Learning outcomes
 * angular has a nice piping system

### Week 9-10 (14.11.2018-28.11.2018)
#### Challenges
 * adding last features
   * markdown support for job description
   * company logo search on Bing as **surprise feature** 🎉 
 * finding and fixing many bugs
#### Risks
 * implementation of (big) new features could introduce new additional bugs ⚡️ 
#### Learning outcomes
 * we are now experts of markdown (mainly because it is used on github and in our job description)
 * learned how a big external API like the Bing Image Search API works
 * you should never talk about further ideas in front of the customer 😬 (reason why we had to implement markdown support)

### Week 11-12 (28.11.2018-12.12.2018)
#### Challenges
* get Protractor running for e2e testing
* choose the right tool to present TypeScript documentation
* don't work too much 😓 😅 
#### Risks
* at some point (before the deadline) you need to make a cut, and stop adding new features in order to have enough time for bug fixing
#### Learning outcomes
* start early enough with fixing your final bugs and implementing changes, which resulted from the usability testing session
* web development can be great 😃 and exhausting 😯 at the same 