# Working Effectively Legacy Code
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
