## Remote vs Local EJB Performance
I wanted to investigate what is the performance overhead of remote EJBs. I conducted some benchmarks for remote vs local EJBs on Glassfish 4 using JEE7.

### Environment
Two Oracle Glassfish 4 Open Source Edition instances on different hosts (one running in a VM with a different IP address) were used to conduct the test.

### Methodology

A simple JEE7 ear was created containing a web and an EJB module. The same ear was deployed on two separate instances of Glassfish 4 running on different hosts. The web module makes the EJB call and gets a data heavy data structure.

### Test 1
A remote EJB was called that returned a HashMap containing 100 entries, each entry containing an ArrayList containing 1000 random strings of 25 characters each. In all, the map contains 100100 strings of 25 characters each. Total time was computed for the remote and local EJB calls to complete by taking the difference of current time in milliseconds before and after the call. The test was repeated by calling local EJB instead of the remote one. The local EJB was called using the remote interface within the same ear.

**Remote Call Time**
* Call 1 - 3520 ms
* Call 2 - 2585 ms
* Call 3 - 2468 ms

**Local Call Time**
* Call 1 - 176 ms
* Call 2 - 165 ms
* Call 3 - 168 ms

**Performance Factor**
<br/>
(3520 + 2585 + 2468) / (176 + 165 + 168) = 16.84



### Test 2

I wanted to investigate how much time was actually going into serializing and deserializing 100100 objects and how much time was actually going into transfer of data. So I repeated the above test with the same number of strings but all added as one entry in the hash map. The map returned now contained only 1 entry with one list containing a single string of 2500100 characters giving it the same amount of data as previous test. The EJB call time was computed as in Test 1.

**Remote Call Time**

* Call 1 - 1219 ms
* Call 2 - 1075 ms
* Call 3 - 1242 ms

**Local Call Time**

* Call 1 - 147 ms
* Call 2 - 122 ms
* Call 3 - 114 ms

**Performance Factor**
<br/>
(1219 + 1075 + 1242) / (147 + 122 + 114) = 9.23



 

### Test 3
In general one would not have a data structure with 100K+ objects in it, so another test was constructed in which a map contained a single string of 250 characters. Here are the results.

**Remote Call Time**
* Call 1 - 34 ms
* Call 2 - 8 ms
* Call 3 - 10 ms

**Local Call Time**
* Call 1 - 6 ms
* Call 2 - 0 ms
* Call 3 - 1 ms

 

**Performance Factor**
<br/>
(34 + 8 + 10) / (6 + 0 + 1) = 7.42



### Interpretation of Test Results
It is clear that remote EJBs have a significant performance overhead (on an average by a factor of 10). However, that overhead is split between object serialization / deserialization on both ends and the time it takes data to travel from remote host to localhost which is by the very nature of any distributed application. Also, in these tests, both remote and local host were running on the same physical machine (remote host running in a VM). Two glassfish instances running on the same physical disk can seriously impact the performance. This likely degraded the remote EJB performance to some extent.

### Remote EJBs on Glassfish 4
There are a few things that are absolutely necessary to successfully call remote EJBs on Glassfish 4. These are -

Declare ejb-ref in web.xml of the web module


```xml
<ejb-ref>
    <ejb-ref-name>ejb/MyBean</ejb-ref-name>
    <ejb-ref-type>Session</ejb-ref-type>
    <remote>com.acid.remote2.ejb.MyName</remote>
 </ejb-ref>
```


Create glassfish-web.xml file in web module/WEB-INF and add the following entry. The JNDI name will be the same as if you were depoying it locally except that it will be prefixed with **corbaname:iiop:172.23.1.194:3700#** where this prefix contains the host name / IP address and port number of the remote host where the ORB listener is listening for remote EJB clients. 

```xml
<ejb-ref>
   <ejb-ref-name>ejb/MyBean</ejb-ref-name>
   <jndi-name>corbaname:iiop:172.23.1.194:3700#java:global/remote-1.0-SNAPSHOT/remote2-ejb-1.0-SNAPSHOT/MyNameBean!com.acid.remote2.ejb.MyName</jndi-name> 
</ejb-ref>	
```

In the above corbaname 'MyNameBean' is the concrete implementation of EJB and MyName is the remote interface.

On the remote host 172.23.1.194, you need to make sure that ORB listener is bound to the correct IP Address / host name and not 0.0.0.0. This can be changed on **Glassfish Admin Console -- > Configurations -- > server-config -- > ORB -- > IIOP Listeners – > orb-listener-1**. Without this change, remote look up will not work. 

Now you can inject EJB in your web component just as you would inject a local EJB

```java
@EJB(name="ejb/MyBean")
private MyName sessionBean;
```

The beauty of this approach is that if you need to change remote EJBs to local EJBs, you just need to change the mapping in glassfish-web.xml and nothing else needs to change in the application. Here is how the local EJB entry will look in glassfish-web.xml. Note that this EJB still uses a Remote interface is not a true local 
bean (one without a remote interface).

```xml
<ejb-ref>
   <ejb-ref-name>ejb/MyBean</ejb-ref-name>
   <jndi-name>java:global/remote-1.0-SNAPSHOT/remote2-ejb-1.0-SNAPSHOT/MyNameBean!com.acid.remote2.ejb.MyName</jndi-name>
</ejb-ref>	
```

The above declared name is exactly the same as Glassfish 4 server spits out while starting up the application.

I could not get the remote lookup to work using programmatic lookup using InitialContext even after specifying remote host and port in InitialContext properties.
