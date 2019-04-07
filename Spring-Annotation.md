## Scanning for Component Classes:
* Spring will scan your java classes for special annotation
* Automatically register the bean in the Spring container

## Development Process:

**Enable Component scanning in Spring configuration file.**

<!-- add entry to enable component scanning -->
<context:component-scan base-package="com.luv2code.springdemo" />
	
**Add the @Component Annotation to your java classes.**

`@Component`
`public class TennisCoach implements Coach {`
	
	`@Override`
	`public String getDailyWorkout() {`
		`return "Practice your backhand volley";`
	`}`
`}`	
	
Alternatively you can also provide bean Name

`@Component("tennisCoach")`
`public class TennisCoach implements Coach {`
	
	`@Override`
	`public String getDailyWorkout() {`
		`return "Practice your backhand volley";`
	`}`
`}`	

**Retrieve the bean from Spring container**

`Coach theCoach = context.getBean("tennisCoach", Coach.class)`

**Default Bean Id**

You don't need to explicitly define bean id in @Component annotation. Spring will automatically create default bean id as
lowercase class name. for Example class name is TenisCoach, then default bean id is tenisCoach.
