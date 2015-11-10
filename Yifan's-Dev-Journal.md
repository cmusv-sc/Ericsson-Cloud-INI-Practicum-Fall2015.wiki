##About Spring Cloud
It's pretty easy to use spring cloud to develop a MVP CRUD web application backend since spring cloud plays pretty nice with MongoDB and also have the basic Spring Bootstrap to take care of a lot basic hassles. Although, coming from other framework, it may be a little bit uncomfortable to get familiar with the overhead in Spring itself.

##Frontend Dev in Spring Cloud
Spring plays pretty well with a template engine called [Thymeleaf](http://www.thymeleaf.org/).
By using Thymeleaf, developers could do some basic data binding in the html file. It even provides the functionality to render a list of objects or areas.
We developed our basic frontend using Thymeleaf and Bootstrap. It still has a lot of space to improve but it still has given us some essential visual effects.

##Use a single model project for all microservices
At the beginning of developing, we were creating models everywhere in the system including API gateway and Frontend Servers. It is not bug prone at all. However, we quickly realized we should use Maven help us manage a single model projects for all the micro-services. We did so, and this change saved us a lot of time on debugging some parsing error. 

##Notes on using Eureka
It turns out Eureka needs some time to catch up the new services. Especially when deploying the API gateway.

##RxJava in API Gateway
Using RxJava in api gateway to aggregate multiple micro-services is handy.