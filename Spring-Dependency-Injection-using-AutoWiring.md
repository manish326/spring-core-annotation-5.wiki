## AutoWiring

* For dependancy injection, Spring can use auto wiring.
* Spring will look for a class that matches property.
   
  -matches by type: class or interface
* Spring will inject it automatically, hence it is auto wire.

## Autowiring Injection Type

* Constructor Injection
* Setter Injection
* Field injection

## Constructor Injection

**Example1: With @Autowire**

    `@Autowired`
    `public TennisCoach(FortuneService theFortuneService) {`
        `System.out.println(" theFortuneService " + theFortuneService);`
        `fortuneService = theFortuneService;`
    `}`
	
**Example:  Without @Autowire**

   `//@Autowired`

    `public TennisCoach(FortuneService theFortuneService) {`

        `System.out.println(" theFortuneService " + theFortuneService);`

        `fortuneService = theFortuneService;`

    `}`

This is a new feature of Spring 4.3.
As of Spring Framework 4.3, an @Autowired annotation on such a constructor is no longer necessary
if the target bean only defines one constructor to begin with. However, if several constructors 
are available, at least one must be annotated to teach the container which one to use.

## Setter injection:
Inject dependencies by calling setter method on your class

	`@Autowired`
	`public void setFortuneService(FortuneService theFortuneService) {`
		`System.out.println(">> TennisCoach: inside setFortuneService() method");`
		`this.fortuneService = theFortuneService;`
	`}`

## Method Injection:

Inject dependencies by calling ANY method on your class.

        `@Autowired`
	`public void doSomeCrazyStuff(FortuneService theFortuneService) {`
		`System.out.println(">> TennisCoach: inside setFortuneService() method");`
		`this.fortuneService = theFortuneService;`
	`}`

## Field Injection:

* Inject dependencies by setting field values on your class directly. (Even private field)
* Accomplished using java reflection
* No need for setter method

`public class TennisCoach implements Coach {`

	`@Autowired`
	`private FortuneService fortuneService;	`
	
	`...`
`}`

## Annotation Autowiring and Qualifiers

If there are multiple implementation of same dependency type, then spring is not inteligent to detect which one to use.

**Solution: Be Specific - use @Qualifier**

`public class TennisCoach implements Coach {`

	`@Autowired`
	`@Qualifier("happyFortuneService")`
	`private FortuneService fortuneService;`
	
	`...	`
`}`

**Can apply @Qualifier annotation to **

* Constructor injection
* Setter injection method
* Field injection

## How to inject properties file using Java annotations

**Add the following lines:**

    <context:property-placeholder location="classpath:sport.properties"/>  

This should appear just after the <context:component-scan .../> line

@Value("${foo.email}")

private String email;
    
@Value("${foo.team}")

private String team;