    Hibernate is an Object Relational Mapping (ORM) tool used to map java objects and database tables.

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
<pre> > Hibernate eliminates all the boiler-plate code that comes with JDBC. 
 > It supports HQL (Hibernate Query Language) which is more object oriented. 
 > It provides transaction management implicitly. 
 > Hiberante throws JDBCException or HibernateException which are unchecked exceptions, so we don't 
   need to worry about handling using try and catch.
 > Hibernate supports caching for better performance. </pre>

![whyhi](https://github.com/ayushmathur94/Hibernate/blob/main/whyhi.JPG)

### What are the important interfaces used in Hibernate ?
    1.) Session Factory (org.hibernate.SessionFactory) 
    <code> Instance of SessionFactory is used to retrieve Session Objects for database operations. We need to initialize it once and can cache 
    it to reuse it again and again. Its like one SessionFactory Object per database  connection. ie. Like 1 for mysql and 1 for oracle.</code>





