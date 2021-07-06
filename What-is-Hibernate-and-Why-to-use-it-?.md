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
<pre> 1.) Session Factory (org.hibernate.SessionFactory) 
    Instance of SessionFactory is used to retrieve Session Objects for database operations. We need to
    initialize it once and can cache it to reuse it again and again. Its like one SessionFactory Object
    per database connection. ie. Like 1 for mysql and 1 for oracle. </pre>


![sf](https://github.com/ayushmathur94/Hibernate/blob/main/sf.PNG)

<pre> 2.)  Session (org.hibernate.Session)
It is factory for transction i.e. It is from SessionFactory we get Session Object and from Session we get Transaction Object.
Session Object is used for connecting application with persistent store like hibernate framework/DB. 
It is used to get a physical connection with the database.
It also provides methods for CRUD operations.

3.) Transaction (org.hibernate.Transaction) 
Transaction specifies single/atomic units of work. i.e. we start a transaction in which we perform operations like CRUD operations 
all these operations may be part of one transaction and once operations are done, we can commit it and if it is failing we can rollback it. </pre>

<pre>
    programmatically :
    
    SessionFactory factory = metadata.getSessionFactoryBuilder().build();
    Session session = factory.openSession();
    Transaction t = session.beginTransaction();
    session.save(persistentObj);        // save , get , update , delete a model (entity bean)
    t.commit();
    factory.close();
    session.close();

</pre>

### What are the important annotations used in Hibernate ?
<pre> Important annotations used in Hibernate are : 

1.) javax.persistence.Entity (@Entity) : 
@Entity is used with model classes to specify that they are entity beans.

2.) javax.persistence.Table (@Table) : 
@Table is used with entity beans to define the corresponding tablename in database.

3.) javax.persistence.Access (@Access) : 
@Access is used to define the access type, either field or property. Default value is field and if we want hibernate to 
use getter/setter methods then we need to set it to property. 
eg. @Access(value=AccessType.PROPERTY)

4.) javax.persistence.Id (@Id) : 
@Id is used to define the primary key in the entity bean.

5.) javax.persistence.EmbeddedId (@EmbeddedId) : 
@EmbeddedId is used to define composite primary key in the entity bean. (composite primary key is pimary key made of more than one column)

6.) javax.persistence.Column (@Column) : 
@Column is used to define the column name in database table.

7.) javax.persostence.GeneratedValue (@GeneratedValue)
@GeneratedValue is used to define the strategy to be used for generation of primary key. It is used in conjunction with javax.persistence.GenerationType enum. eg : GenerationType.IDENTITY 

8.) javax.persistence.OneToOne (@OneToOne)
@OneToOne is used to deifne the one-to-one mapping between two entity beans.
Similar Annotations are : 
@OneToMany
@ManyToOne
@ManyToMany

9.)org.hibernate.annotations.Cascade (@Cascade)
@Cascade is used to define the cascading between two entity beans used with mappings.
It works in conjunction with org.hibernate.annotations.CascadeType.

10.) javax.persistence.PrimaryKeyJoinColumn (@PrimaryKeyJoinColumn)
@PrimaryKeyJoinColumn is used to define property for foreign key. 
It is used with : 
org.hibernate.annotations.GenericGenerator
org.hibernate.annotations.Parameter

eg: Two Tables :  Employees    Address 
If Address is FK in Employees then we can use @PrimaryKeyJoinColumn on Address so that we do not end up adding some of those addresses 
which are not present in Address Table.

</pre>




### What are the different types of assiciation mappings ?
 **1.) OneToOne**
<pre> eg Employee              Phone No.

1 Employee is associated with 1 mobile number.
oR
1 mobile number is associated with 1 Employee

code: @OneToOne(targetEntity=Cars.class)
private Cars car;

If we have two entity beans Engine and Cars,
We will have car in Engine bean with OneToOne Mapping.  (1 engine can have 1 car / 1 car can have 1 engine)   </pre>
________________________________________________________________________________________________________________

**2.) ManyToOne**
<pre>eg  Student               Address
Many Students are stayning at one address.

class Student{
@ManyToOne(cascade=CascadeType.All)
private Address address;
}

</pre>
_________________________________________

**3.) ManyToMany**  
<pre>eg  Student               Degree </pre>

![mtm](https://github.com/ayushmathur94/Hibernate/blob/main/mtm.png)

<pre>
class Student{
@ManyToMany(targetEntity=Degree.class, cascade={CascadeType.ALL})
@JoinTable(name="DegreeStudentThirdTable", 
joinColumns={@JoinColumn(name="StudentId"})
inverseJoinColumns={@JoinColumn(name="DegreeId")})
private List<Degree> degree;

</pre>
_____________________________________________________

### What is Hibernate Configuration File ?

Hibernate Configuration File contains database specific configurations and used to initialize SessionFactory. 
It contains properties related to the database and its drivers.
name: hibernate.cfg.xml
 
<pre>          
<?xml version='1.0' encoding='UTF-8'>
<!DOCTYPE hibernate-configuration PUBLIC 
               "-//Hibernate/Hibernate Configuration DTD 5.3//EN"
               "http://hibernate.sourceforge.net/hibernate-configuration-5.3.dtd">


<hibernate-configuration>
   <session-factory>
      <property name="hbm2ddl.auto">update</property>
      <property name="dialect">org.hibernate.dialect.Oracle9Dialect</property>
      <property name="connection.url">jdbc:oracle:thin:@localhost:1521:xe</property>
      <property name="connection.username">codedecode</property>
      <property name="connection.password">codedecode</property>
      <property name="connection.driver_class">oracle.jdbc.driver.OracleDriver</property>
     <mapping resource="employee.hbm.xml"/>
     </session-factory>
    
</hibernate-configuration> 


</pre>

Once we have all the property here , these properties are used to initialize your session factory. (session factory is used to get the session object with which we can get database physical connection)


If we need to connect to SQL then create another SessionFactory in hibernate configuration file with different (database specific) properties.


__________________________________________________________________________________________________________________________________
### What is Hibernate Configuration File ?

Hibernate mapping file is used to map our objects/class with the database tables.

<pre>
<?xml version='1.0' encoding='UTF-8'?>
<!DOCTYPE hibernate-mapping PUBLIC 
   "-//Hibernate/Hibernate Mapping DTD 5.3//EN"
   "http://hibernate.sourceforge.net/hibernate-mapping-5.3.dtd">

<hibernate-mapping>
<class name="com.codedecode.Employee" table="empTable">
  <id name="id">
   <generator class="assigned"></generator>
  </id>

<property name="firstName"></property>
<property name="lastName"></property>
</class>

</hibernate-mapping>





