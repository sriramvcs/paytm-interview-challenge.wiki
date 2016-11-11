#Welcome to the paytm-interview-challenge wiki!

##Assumptions Made
In this project I have attempted to create a workflow to manage performance reviews of employees. Based on the requirements, I have identified two actors, the admin and the employee. Admin can be classified as a higher order employee (with more privileges than a regular employee), but for the sake of this project we will identify them separately. 

###Admin Workflow

The actions that the admin can perform is illustrated in the diagram below.



![](https://github.com/sriramvcs/paytm-interview-challenge/blob/master/img/admin.png)

The admin has the ability to Create/Read/Update and delete employees and also can create reviews for employees. The admin can also assign reviews to other employees for feedback. One employee review may have more than one reviewer. 


###Employee Workflow

The employee can view the feedbacks assigned to him/her by the admin. The employee can act on them by updating the feedbacks and submitting them. 

![](https://github.com/sriramvcs/paytm-interview-challenge/blob/master/img/emp.png)


Employee and admin may very well be drawn from the same pool, but with varying privileges which allow them to perform a variety of actions. For the sack of simplicity, we look at them as two different actors in this system.


##Data Model Design

From the above assumptions, it is clear than there are 3 entities:
1. Employee
2. Reviews
3. Feedbacks
 In this system and all the paths/actions in the workflows illustrated above deal with the relationship between the entities. The ER diagram below explains the types of relationships between the 3 entities.

![](https://github.com/sriramvcs/paytm-interview-challenge/blob/master/img/paytm_er_diagram.png)

The employee entity has a 1 to many relationship with reviews, which means that 1 employee can be associated with many reviews and the employee entity shares a similar 1 to many relationship with the feedbacks as well. Also, 1 review can have feedbacks from several reviewers, hence the review-feedback is also a 1 to many relationship.

## Software design

In this section we talk the software design and interaction with the data store. The diagram below is snapshot of the software design.

![](https://github.com/sriramvcs/paytm-interview-challenge/blob/master/img/Package%20Diagram.png)

1. The datastore contains all the employees,reviews and feedback data. The DAO layer is the data access object layer whose principle job is to provide access to data stored in the DB. The various services query the DAO layer for data. 
2. The services layer, contains all the business logic pertaining to this application. It is disconnected from the DAO and the controllers for this very purpose.
3. The controllers handle all the incoming requests for data and rout them to the specific services.

This layered architecture works on the premise of separating concerns, so that adding/removing new features is easy. Design/code change will also be easy if similar items are grouped together. It may look verbose at first, but when this application becomes larger and when the number of developers increase, this design will serve as a good foundation for adding new features independently and quickly without too much code churn.

##Technologies Used

###Mysql datastore
Using a relational datastore to store all our data.

###Spring boot

https://projects.spring.io/spring-boot/

Spring boot is a turn key spring web framework that gives you all the bells and whistles of Spring 4 and it is extremely easy to get your application up and running. It also contains an embedded web server (tomcat by default), so I don't have to worry about deploying the application.

###Thymeleaf
http://www.thymeleaf.org/
Thymeleaf is a server side templating engine akin to http://handlebarsjs.com/ or Jade (Pug) https://www.npmjs.com/package/pug

###React
https://facebook.github.io/react/
I'm using react and react related libraries for the first time. Declarative UI development was fun, coming from JSP/JSF world and angularjs
I also used, react-router and react-bootstrap for routing and CSS respectively. 

###Bower
https://bower.io/
Using bower to manage all frontend dependencies

###Maven
https://maven.apache.org/
Using maven to manage all server side dependencies. In the future I would use maven-frontend-plugin to manage frontend dependencies using macen instead of using a separate dependency manager for frontend.