from **https://spring.io/blog/2013/05/11/content-negotiation-using-spring-mvc **

> Enabling Content Negotiation in Spring MVC
> Spring supports a couple of conventions for selecting the format required: URL suffixes and/or a URL parameter. These work alongside the use of Accept headers. As a result, the content-type can be requested in any of three ways. By default they are checked in this order:

> * Add a path extension (suffix) in the URL. So, if the incoming URL is something like http://myserver/myapp/accounts/list.html then HTML is required. For a spreadsheet the URL should be http://myserver/myapp/accounts/list.xls. The suffix to media-type mapping is automatically defined via the JavaBeans Activation Framework or JAF (so activation.jar must be on the class path).
> * A URL parameter like this: http://myserver/myapp/accounts/list?format=xls. The name of the parameter is format by default, but this may be changed. Using a parameter is disabled by default, but when enabled, it is checked second.
> * Finally the Accept HTTP header property is checked. This is how HTTP is actually defined to work, but, as previously mentioned, it can be problematic to use.
> The Java Configuration to set this up, looks like this. Simply customize the predefined content negotiation manager via its configurer. Note the MediaType helper class has predefined constants for most well-known media-types.

`
   @Override
   public void configureContentNegotiation(ContentNegotiationConfigurer configurer) {  
       configurer.favorPathExtension(false).  
       favorParameter(false).  
       ignoreAcceptHeader(true).  
       useJaf(false).  
       defaultContentType(MediaType.APPLICATION_JSON);  
   }
`
* Add a path extension (suffix) in the URL.
--->favorPathExtension(false).
===>useJaf(true/false) ----> Jaf  means "The suffix to media-type mapping is automatically defined via the JavaBeans Activation Framework".
* A URL parameter like this: http://myserver/myapp/accounts/list?format=xls. 
--->favorParameter(false)
* Finally the Accept HTTP header property is checked.
--->ignoreAcceptHeader(true)
