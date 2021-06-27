 <code>   Hibernate is an Obejct Relational Mapping (ORM) tool used to map java objects and database tables.

![orm](https://github.com/ayushmathur94/Hibernate/blob/main/orm.JPG)

###  How mapping is done between objects and database tables? 

 <code> Hibernate provides us two methods so that we can connect with database tables first is JPA annotations and second is XML 
    configuration.


### How come Hibernate uses JPA Annotations ?
<code> Hibernate is nothing but an implementation of JPA. JPA is just like an interface. JPA is like what to do and Hibernate is how 
   to do it. Hence we can use JPA annotations while connecting objects to our database. Hibernate provides JPA implementation hence we 
   can use JPA annotations as well as xml configurations to achieve this mapping.

![hibjpa](https://github.com/ayushmathur94/Hibernate/blob/main/Slide1.JPG)

### Why hibernate ? why not simple JDBC ?
<code> > Hibernate eliminates all the boiler-plate code that comes with JDBC. </code> <br/>
<code> > It supports HQL (Hibernate Query Language) which is more object oriented. </code> <br/>
<code> > It provides transaction management implicitly. </code> <br/>
<code> > Hiberante throws JDBCException or HibernateException which are unchecked exceptions, so we don't need to worry about handling 
    using try and catch. </code> <br/>
<code> > Hibernate supports caching for better performance. </code> <br/>

![whyhi](https://github.com/ayushmathur94/Hibernate/blob/main/whyhi.JPG)

### What are the important interfaces used in Hibernate ?
<pre> 1.) Session Factory (org.hibernate.SessionFactory)
Instance of SessionFactory is used to retrive Session Object





