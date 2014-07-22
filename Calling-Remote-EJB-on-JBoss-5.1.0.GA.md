### How to call a remote EJB on JBoss 5.1.0.GA
You need certain JBoss jars to be able to successfully call a remote EJB on JBoss 5.1. Include the following maven entry in your client project. This will pull all the dependencies you need to make a successful call.

```xml
	<dependency>  
		 <groupId>org.jboss.jbossas</groupId>  
		 <artifactId>jboss-as-client</artifactId>  
		 <type>pom</type>  
		 <version>5.1.0.GA</version>  
	 </dependency>  	
```

Now you can create a class containing the following code to call remote EJB.

```Java
		Properties jndiProps = new Properties();
		jndiProps.put(Context.INITIAL_CONTEXT_FACTORY, "org.jnp.interfaces.NamingContextFactory");
		jndiProps.put(Context.URL_PKG_PREFIXES, "org.jboss.naming:org.jnp.interfaces");
		
		jndiProps.put(Context.PROVIDER_URL,"jnp://"+remoteJndiHost+":"+remoteJndiPort);
		
		Context ctx;
		MyServiceRemote client = null;
		try {
			ctx = new InitialContext(jndiProps);
			client = (MyServiceRemote) ctx.lookup("MyServiceBean/remote-com.company.service.MyServiceRemote");
			System.out.println("Obj = " + client);
		} catch (NamingException e) {
			e.printStackTrace();
		}

        client.doStuff();

```
**Troubleshooting**
* The argument passed to lookup method is exactly the same name as JBoss prints out during start up. If you don't use the same name, the lookup will fail.

* You must have the copy of the remote interface MyRemoteInterface in the package 'com.company.service' in the calling client's classpath. This interface need not have all the methods of the remote interface, just the ones you need will suffice.

* Make sure the JBoss server is advertising the EJB at correct host and port. You can check this by going to **JMX Console** -> **service=Naming**. Look at the **bindAddress** and **Port**. Make sure the bindAddress is a client accessible IP address or host name (and not 127.0.0.1 or localhost). Genrereally the default port is 1099. These are the host name and port values that your client should be using.