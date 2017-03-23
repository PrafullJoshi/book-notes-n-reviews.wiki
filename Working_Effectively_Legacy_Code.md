# Working Effectively Legacy Code
## Changing the softwares
Its mandatory, no escape
## Usual concerns
### I don't have much time but I have to change it
- Go for refactoring techniques for legacy code. 
- No TDD applied for these scenarios, here production code is refactored with some confidence and techniques to have less impact
  1. Sprouting Class / Sprouting Method
Create new classes or methods from the production code and then add new feature to it. As much as possible keep the sprouted elements separate
  2. Separation of Concerns
  3. Wrapping Class / Wrapping Method
Create delegates. Wrap existing production method, refactor it with new name, create new method with old rProduction method not to affect client. And then create own new algorithm for production method to execute.

### It takes forever to make the change
Its mainly because of **Lag Time**, the time to get response. Change to code and how must time it takes to get its response about correctness.
- Breaking Dependencies Techniques to be applied here.

### How do I add the feature

