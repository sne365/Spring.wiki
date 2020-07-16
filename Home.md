# Spring MVC Errors:

* 1. Missing artifact javax.servlet.jsp.jstl:jstl:jar:1.2

* 2. error: 'dependencies.dependency.version' for javax.servlet:jsp-api:jar is missing.
* 3. o.s.w.s.r.ResourceHttpRequestHandler : Path with "WEB-INF" or "META-INF":

for the above errors while attempting to render JSP file, maven dependency should be added. As of 08/07/2020 it is working

see link for reference,[link](https://www.andygibson.net/blog/quickbyte/jstl-missing-from-maven-repositories/)


# If spring actuator endpints are not working 
1. we need to add /actuator/metrics in recent update as of 08/07/2020 it is working
2. also add below line in properties file. 

management.endpoints.web.exposure.include=env,health,metrics


for ex:
* http://localhost:8090/actuator/metrics
* http://localhost:8090/actuator/health

# The method addResourceHandlers(ResourceHandlerRegistry) of type Configclass must override a superclass method
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'resourceHandlerMapping' defined in class path resource 

The error occurs for maven imported project into eclipse, so add below in pom.xml
<properties>
   ...
   <maven.compiler.source>1.8</maven.compiler.source>
   <maven.compiler.target>1.8</maven.compiler.target>
</properties>

# Pointcut is not well-formed: expecting 'name pattern' at character position 38
execution(*com.appdev.ws.appdev.*.*.*(..))

pay attention to "... (* com.appdev..."

* and a space should be used.


	