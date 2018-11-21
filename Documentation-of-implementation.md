This is where important documentation in the process of the implementation is stored...


***

* Implemented Routing to the Frontend with the Angular RouterModule
* Implemented User Login System with help from the Express-Session package
* Changed "Access-Control-Allow-..." to work with Cookies 
* Implemented User Control System
* Connected Job to User
* Refactored Skills in backend, s.t. they are now part of a Job and not a own Object
* Implemented logic that an employer can change his Job posting and Job stays online with the old data while the changes aren't approved by a admin
* Implemented Company -> Name and Logo -> same approved logic as with Jobs
* Massively improved GUI
* Implemented User can be suspended -> Jobs get invisible and user can't login -> user can be reactivated and Jobs get 
visible again
* Big Refactoring of the Backend
    * Totally new routing mechanism
    * Use of Express-Middleware
    * Use Express CORS (Cross-Origin Resource Sharing)
    * Database is now truly relational
* Replaced own Modal with Angular Material Dialog
* Implemented Cookie-Consent -> user has to accept cookies before login
* Global Error-Message handling
* Implemented additional Job details like temporary/unlimited job, contact details, ...
* Implemented validation logic to the jobs -> for example there has to be a valid phone number
* Added Pagination and Sorting of Jobs
* Implemented Badges o Menu to show the number of open jobs / user to approve
* Implemented Markdown for the job description
* Implemented Surprise feature
