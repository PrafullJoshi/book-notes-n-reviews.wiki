# Working Effectively Legacy Code

## Glossary 
1. Seam - The place in system where behavior can be varied without change or editing the code. E.g. the polymorphic functions where runtime implementation can be decided to go with.
2. TDD - Test Driven Development, the sysem development which is driven by Tests.
3. FIRST Principle for Tests - Fast, Isolated, Repeatable, Self Verifying, Timely
4. Test Harness - Piece of software than enables Unit Testing
5. Effect Sketch - Dependency diagram, not to follow UML but draw understand and scratch it
6. Pinch Point - Most narrowing point in effect sketch, ideal place to test 


## Changing the softwares
Its mandatory, no escape
## Usual concerns
### 6) I don't have much time but I have to change it
- Go for refactoring techniques for legacy code. 
- No TDD applied for these scenarios, here production code is refactored with some confidence and techniques to have less impact
  1. Sprouting Class / Sprouting Method
- Create new classes or methods from the production code and then add new feature to it. As much as possible keep the sprouted elements separate
- Tempting Temporaries - All temporary variables and conditions to include the new feature should be avoided.
  2. Separation of Concerns
  3. Wrapping Class / Wrapping Method
 - Create delegates. Wrap existing production method, refactor it with new name, create new method with old Production method not to affect client. And then create own new algorithm for production method to execute.
- Can also be termed as Decorators. But too many decorators spoils code (Onion layers makes eyes water) 

### 7) It takes forever to make the change
Its mainly because of **Lag Time**, the time to get response. Change to code and how must time it takes to get its response about correctness.
- Breaking Dependencies Techniques to be applied here.

### 8) How do I add the feature
Legacy code do not have Tests around it and getting them around is more difficult.
So usually people tends to go for Sprouting/Wrapping methods around. But that has its own problems like
- Duplicates
- No tests
- fear to change
Hence the main focus should be to get legacy code under tests.

**HOW**
1. TDD (Kent Beck's book Test-Driven Development by Example)
Red - Green - Refactor principle
One thing in focus at a time, helps legacy refactoring.
2. Programming by Difference
- Specially for OO Code.
- Works on Inheritance concepts But Inheritance when used excessively can make code difficult to understand, hence refactoring in the end after making tests run and getting legacy code covered is necessary.
- Might need Private to Protected change for methods for overriding in test classes.
- Care to be taken while overriding classes when 2 tests conflicts with requirement to return values from a overridden method. Focus should always to refactor Legacy code to absorb testing nature.
- While refactoring legacy code, we might violate SRP but should be fine and mark it as candidate for future refactoring once the code comes under tests.
- Also when the classes are inherited for certain behaviour to make code under test, it might violate LSP as well when the inherited version focuses on specific thing and child might not be fully substituting the Super.

### 9) I cant get this class into Test Harness
- Class object cannot be created
- Test harness cannot build the class in it
- Constructor has side effects
- Constructor does so many things in it

Following cases are faced in legacy -
1. The case of irritating parameters
- Pass Null or Null Object Pattern
- Extract Interface - for parallel implementation for Test OR Override production class to override required behaviour.
- Subclass and override

2. THe case of hidden dependency -
- Parameterize the constructor having hidden depednecy
      - Extract interface for those parameters whose implementation is to be replaced for tesitng
- Preserve Constructor - overload with parameters for backward compatibility
- Extract n override Getter (Not a good option but can be used in case required)

3. The case of Construction Blob
When no of parameters to constructor increases to large extent, beucase we have to remove Hiddne Dependency -
- Factory Method
- Supercede Instance Variable (Mainly recommended for C++ where factory methods like virtual functions cannot be called from constructor, for Java and C# use Factory Method to large extent)

4. The case of irritating Global Dependency
When class under test have many Global Variable state initialized at various places, includes Static Factories
- Try to remove Singletonness of the Factory, protected Constructor will do to inject new instane at runtime for test.
- Introduce Static Setter (Superseding method for getInstance())
    - Have 'ForTest' in method name.
    - Similar to instantiating, there should be cleanup method as well, should be cofigured in setup() and tearDown() of tests

5. The case if horrible Include Dependencies
- C++ specific, should not be used at general places.

6. The case of Onion Parameter
- Constructor need an argument, which internally takes lots of objects for its creation.
- Create Interface for Argument Class, even if has suprt inherited behavior, make parallel Interface to Super Class and runtime replace the Fake Implementation.

7. The case of Aliased Parameter

### 10) I cant run this Method into Test Harness
Getting methods under Test environment
1. THe case if Hidden Method
- Private Method, change the visibility or create new methods with more visibility in Prod Class which calls provate method there. Focus is to get class n methods under test

2. The case of "Helpful" Language Features
- Private and final Language API cannot be tested nor subclassed.
- Then "Adapt Parameter", look for interface the Language works with and make production code with with interfaces
- FOr test use Fake Implementation at place of Real.

3. The case of Undetectable Side Effects
- Production method doing many things in background, returning Void
- Extract methods - (Command Query Separation) Clear naming with intentions

### 11) I Need to make change. What Methods should I Test?
Reasoning
1. Reasoning about effects 
- Change in production method for getting it under test and finding the impact of change in it at other places.
- IDE Support 
2. Reasoning Forward ??

3. Effect Propagation
- Change Point - Place where the change starts
- Call by reference and change in it reflects at other places
- Heuristic Used while looking at Effects
  - Method to change and its callers, if it returns any Value
  - Super and Sub class for that class using this method or global state
  - Parameters modification by reference
  - Global State change if any

4. Tools for Effect Reasoning
- Deep knowledge about the Language, keywords, scope of variables, access modifiers etc

5. Learning from Effect Analysis
6. Simplifying the effect sketches
- Effects and Encapsulation. In well encapsulated code there are fewer path we need to traverse when try to understande the codebase.
  - But in order to get code under test, this encapsulation can be held at stake for some good reason.
  - After making code under test, encapsulation can be enhanced at any point in time.
- Encapsulation is a tool to understand the code

### 12) I Need to make many changes in one area. DO I have to break all dependencies?
- Probably NOT.
- Interception Point Detection
  - THe point at which Effect can be sensed. The best point needs to be judged.
  - Should be near to Change Point, but not always true.
- Pinch Point
  - Narrowing point in Effect Sketch
  - It is determined by Change Point
  - When Test is applied to this Pinch Point, maximum code will be covered which is responsible for getting flow/effet to that narrowing point
- Pinh Point Traps
  - Test at this point can grow large enough to test cluster of class and start turning in Integration Test
  - It should be Unit as much as possible, hence once covered cluster of classes start refactoring, faking and getting individual class under test.
  - Test should not take large amount of time to get it executed.

### 13) I Need to make change, I don't know what tests to write
In legacy code, the tests are written mainly to Preserve Behavior and not to Find Bugs.
Change in future in code under test make sure the original behavior is preserved and new behavior will be specified without Bug.
- Characterization Tests 
  - Tests the characterizes current behavior of system.
  - We r not writing Black Box tests, hence we can see the code and write test to cover all scenarios.
- Characterizing Classes
- Targeted Testing


### 14)

### 15) My Application is all API Calls
- Skin and Wrap API with Preserve Signatures Delegates which delegagates to Production or Fake implementations of API wrapper.
- Responsibility Based Extraction

### 16) I dont understand the code well enough to Change it.
- Always opt for Notes/Sketchings, propagate habit
- Listing Markup (Refactoring, Simplifying, undestanding, extracting, effect understanding)
- Scratch Refactoring - Check out the code, refactor it to most extent for understanding it thoroughly, then throw away the code. 
- Delete unused/commented code

### 17) My Application has no structure
- Developers do not understand overall structure and apply hacks. Since hacks are the only area they know well, more n more hacks are applied.
- Preserve Architecture - In order not to degrade Architecure, it must be understood by each developer and team effort, knowledge sharing must be there.
1. Telling the story of the System. Simple words, no details. Can eb repeated. (JUnit story for reference in this Chapter.)
2. Naked CRC - Class, Responsibility, Collaborations Diagram
  - Cards represnting Class Instance and its responsibilites
  - Physical cards movement and overlapping and explaining the system.

### 18) My Test Code is in the Way
- Mixing of Test code and Production code making understanding difficult
1. Class Naming Convention
  - Prefix or Suffix with 'Test'. Prefer with Suffix becasue all resources listed Alphabetically will show Classes and their Tests sequenctially.
  - Prefix with 'Fake'. These will appear in List as grouped. easy to recognize all Fakes in Codebase.
  - 'Testing' Prefix for classes that override some behavior from Production Class. All 'Testing' classes should appear together in list of resources.
2. Test Location
  - Same package in dedicated folders for Tests.
  - E.g. Maven has test folder dedicated for tests.

### 19) My Project is not OO. How do I make changes
- For Procedural Code
- TDD

### 20) This class is too big and I don't want it Get more bigger.
- These classes hide too much.
- SRP to follow
- Sprout Method, Sprout Class refactoring
1. Seeing Responsibilities
  - Heuristics to be used to see Responsibilites
  Heuristic#1 - Grouping Methods - Listing them down and grouping for purpose of their existance. THis might need refactoring method names, could be big but should show the purpose.
  
  Heuristic#2 - Look for Hidden Methods - Private and Protected ones. If Private method cannot be testd, chances are this method should have been to other calss as Public.
  
  Heuristic#3 - Look for decisions that can be Changed. Decisions like communication with 3rd party, external code, DB etc that can be changed.
  
  Heuristic#4 - Look for internal relationships. (Effect sketches, Feature Cketches)
  
  Heuristic#5 - Look at the Primary responsibility of the Class. Describe that in single sentence. If interface itself violets the rule, then use ISP Interface Segragation Principle

  Heuristic#6 - Use Scratch Refactoring

  Heuristic#7 - Focus on Current Work. Any deviation can guide us to make separate entities.

## Dependency Braking Techniques
- Extract Interface - Avalable tests will be helpful here
- Extract Method - IDE helps to avoid duplicates with this method
- Lean on Compiler - make changes and compile, remaining dependencies will be identified by compiler.
- Extract and Override Getter
- Superesede Instance Variable
  - getInstance() - supersedeGetInstance()
- Factory Method instead of Constructor Initialization
- Introduce Instance Delegator - For Public Static APIs usually, 
  - remove the singleton access, 
  - Create new class method with preserved signatures
  - Pass the delegator to call place
- Introducing Static Setter
  - For Singleton Classes spcifically
  - Setup Static Setter which will reinitialize the static instance
  - Use tearDown() not to affect other tests.
- Parameterize Constructor - For better injection of instances
- Parameterize Method
- Sprout Class / Sprout Method
- Pull up Feature / Pull Down dependency

1. Adapt Parameters - When Extract INterface wont Work, Parameters are changed. Signature cannot be preserved, but impact made is less. E.g. HttpServletRequest as Parameter
2. Encapsulate GLobal References - Make separate Class for holding GLobal State and runtime inject different values for Testing by
  - Parameterizing Constructor
  - Parameterize Method
  - Introducing Static Setter
3. Extract Implementer - 
  - In absence of Interface for a class
  - Extract Interface with name of old class and copy all ild stuff to new implementer class
  - Lean on compiler for finding places where old class is referred to change it to new implementer


## References - 
1. Martin Fowler's book Refactoring: Improving the Design of Existing Code (Addison-Wesley, 1999).
2.  http://xunitpatterns.com
3. https://www.martinfowler.com/articles/mocksArentStubs.html 