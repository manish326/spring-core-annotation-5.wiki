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