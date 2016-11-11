#Welcome to the paytm-interview-challenge wiki!

##Assumptions Made
In this project I have attempted to create a workflow for to manage performance reviews of employees. Based on the requirements, I identified two actors, the admin and the employee. Admin can be classified as a higher oder employee (with more privileges that a regular employee), but for the sack of this project we will identify them separately. 

###Admin Workflow

The actions that the admin can perform is illustrated in the diagram below.



![](https://github.com/sriramvcs/paytm-interview-challenge/blob/master/img/admin.png)

The admin has the ability to Create/Read/Update and delete employees and also can create reviews for employees. The admin can also assign reviews to other employees for feedback. One employee review may have more than one reviewer. 


###Employee Workflow

The employee can view the feedbacks assigned to him/her by the admin. The employee can act on them by updating the feedbacks and submitting them. 

![](https://github.com/sriramvcs/paytm-interview-challenge/blob/master/img/emp.png)


Employee and admin may very well be drawn from the same pool, but with varying privileges which allow them to perform a variety of actions. For the sack of simplicity, we look at them as two different actors in this system.

   