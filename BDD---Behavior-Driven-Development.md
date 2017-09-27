BDD is an extension of TDD (Test Driven Development). The idea of TDD is that you start writing a unit test that fails, then your code until it succeed and repeat that cycle until the work is done. 

BDD propose to apply this same workflow on another level: you start writing the acceptance tests with your clients, then you develop the features that will make those tests succeed.
BDD defines a Domain Specific Language based on Natural Language to write these acceptance tests, in a way that non-technical collaborators can easily understand them.

The development team will then code the features and the necessary “glue” that will translate the acceptance test in executable code. 

Cucumber is a framework/tool that helps creating tests in this way. We can use Cucumber without BDD, as a tool to make functional tests very well readable. 