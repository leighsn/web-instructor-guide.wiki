## Units

#### Learning Goals:
Students should understand:

+ Routing in Sinatra
+ How to pass data between Sinatra controllers and views
+ The Sinatra MVC design pattern and what each element is responsible for
+ How to use forms to send information in a Sinatra app
+ Mass assignment using params
+ How to integrate ActiveRecord with a Sinatra app for data persistence
+ How to use Active Record in a Sinatra app to persist information
+ The relationship between Active Record and Sinatra
+ How to define REST-ful routes
+ How to build a Sinatra app with a complex domain model


#### Common Points of Confusion
+ Difference between rendering/redirecting
+ Params
+ RESTful conventions - that this is just a convention (no pure logic - you could make them whatever you want)
+ POST/GET vs. PATCH, DELETE - labs introduce this concept but don't clarify that controller actions are post/get only
+ Confusion about the need to remove attr_accessor, initialize, self.all methods when a database/ActiveRecord is used

#### Topics Covered

**REST**
+ Lecture Outline
+ [Sinatra REST Activity](https://github.com/leighsn/web-instructor-guide/blob/master/Sinatra/rest-activity.md) - Students create a chart of routes and their associated AR actions

**Forms**

**ActiveRecord**

**Nested Forms**
+ Lecture Outline

**General Sinatra**
+ [Discussion Questions - CRUD, Routing, Domain Modeling, REST](https://github.com/leighsn/web-instructor-guide/blob/master/Sinatra/Discussion-questions-routing-crud-rest.md)