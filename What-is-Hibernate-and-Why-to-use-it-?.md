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
<pre> > Hibernate eliminates all the boiler-plate code that comes with JDBC. Boiler plate code is nothing but the extensive coding which is required for making JDBC connection to the databases. So many times , you have to write the same type of code again and again to do one particular kind of transaction. Hibernate eliminates that. 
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

![hbxcf](https://github.com/ayushmathur94/Hibernate/blob/main/hbcx.png)     

Once we have all the property here , these properties are used to initialize your session factory. (session factory is used to get the session object with which we can get database physical connection)


If we need to connect to SQL then create another SessionFactory in hibernate configuration file with different (database specific) properties.


__________________________________________________________________________________________________________________________________
### What is Hibernate Mapping File ?

Hibernate mapping file is used to map our objects/class with the database tables.


![hbmp](https://github.com/ayushmathur94/Hibernate/blob/main/hbmp.png)

<pre>
hibernate-mapping : root element 
class : specifies the Persistent class.
id : specifies the primary key attribute in the class.
generator : used to specify mechanism to generate the primary key.
property : specifies the property name of the Persistent class.
</pre>

## Q What are steps to create a sample App of Hibernate ?

<pre>


</pre>


## Difference between openSession and getCurrentSession ?
<pre> 
getCurrentSession() method returns the session bound to the context. (ie. current context session which is
going on). Since this session actually belongs to the context of Hibernate , it is okay if you don't close it.
Once the SessionFactory is closed, this session object gets automatically closed. So you don't have to explicitly 
write a code to close it.

While 

openSession() method helps in opening a new session. (when we don't use the session which is already in the context of hibernate.)
Once we create a new session we have to make sure we also close it once we are done with all our operations.
Also, we should open a new session for each request in a multithreaded environment.
</pre>

## Difference between Session get() and load() method ?
<pre>get() loads the data as soon as it's called whereas load() returns a proxy object and loads data only when it's actually required, so 
load is better because it supports lazy loading.

Since load() throws exception when data is not found, we should use it only when we know data exists.

We should use get() when we <b>want to make sure data exist in database </b>. (data may be present or may not be present) 
</pre>


## What are types of caching in hibernate and describe them.
There are three types of caches in hibernate caching, namely First Level Cache, Second Level Cache and Query Cache.
![cahe](https://github.com/ayushmathur94/Hibernate/blob/main/ca.png)


### why we use caching in our application ?
<pre>Hibernate caches query data to make our application faster and improves performance. (because if we have some data into our cache we don't have to go hit the database again.)
The idea behind cache is to reduce the number of database queries. 
</pre>

## What is First Level Cache ?
<pre> 
&bull; Hibernate First level cache is associated with the Session object. (So remember , SessionFactory gives us the Session object and Session object automatically has the first level cache assiciated with it.) 

&bull; Hibernate First level cache is enabled by default and there is no way to disable it. (Hence hibernate actually gives us some performance by itself, by giving us the first level cache automatically enabled into the Session Object.)
Still hibernate provides us some methods through which we can delete selected objects from the cache or clear the cache completely.

&bull; Any object cached in a session will not be visible to other sessions and when the session is closed all the cached objects will also be lost.
 
</pre>

## What is Second Level Cache ?
<pre>
&bull; Hibernate Second Level Cache is disabled by default but we can enable it through configuration.

&bull; Currently EHCache and Infinispan provides implementation for Hibernate Second level cache and we can use them.

</pre>

## How to configure EHCache 
![q](https://github.com/ayushmathur94/Hibernate/blob/main/em.PNG)

>> &bull; region.factory specifies your EhCacheFactory , it is the Factory from which we get the object of ehcache. <br>
>> &bull; use_second_level_cache , make it true to enable the second level cache. If false , second level cache / ehcache will not be enabled. <br>
>> &bull; use_query_cache , query level cache should always be used in conjunction with second level cache only. Query level cache will never work with first level cache. So, for making query level cache true, first make second level cache true. <br>
>> &bull; configurationResourceName , specify the xml file where all the ehcache configs will be done. <br>  
<br>

![o](https://github.com/ayushmathur94/Hibernate/blob/main/ehr.png)

>> &bull; diskStore : if the cache overflows eg, we have 10 objects capacity on our cache but we have to cache 11th object also. So this is the path 
where the overflown cache data will be stored. <br>
>> &bull; defaultCache : This is the section, where all properties related to cache region are specified. <br>
>> &bull; cache name = "employee"   <<   cache region  <br>
>> &bull; cache name = "StandardQueryCache" << cache region  <br>
>> &bull; cache name = "UpdateTimestampsCache"  << cache region  <br>
<br>

![p](https://github.com/ayushmathur94/Hibernate/blob/main/ec.PNG)
 