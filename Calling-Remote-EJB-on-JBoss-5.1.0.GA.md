### How to call remote EJB on JBoss 5.1.0.GA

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

```
