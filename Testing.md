## Test driven design (TDD)
## Arange, Act, Assert
## Testing frameworks
* xUnit  
* nUnit

## Assertion Frameworks
* https://github.com/shouldly/shouldly
* [Mocking EF](https://www.jankowskimichal.pl/en/2016/01/mocking-dbcontext-and-dbset-with-moq/)

## Mocking Frameworks
Moq,
NSubsitute

In-memory test doubles can be a good way to provide unit test level coverage of bits of your application that use EF. However, when doing this you are using LINQ to Objects to execute queries against in-memory data. This can result in different behavior than using EF’s LINQ provider (LINQ to Entities) to translate queries into SQL that is run against your database.
## Links
* [Test Data Builders Pattern](http://www.natpryce.com/articles/000714.html)

One example of such a difference is loading related data. If you create a series of Blogs that each have related Posts, then when using in-memory data the related Posts will always be loaded for each Blog. However, when running against a database the data will only be loaded if you use the Include method.
For this reason, it is recommended to always include some level of end-to-end testing (in addition to your unit tests) to ensure your application works correctly against a database.


Notes:  
* Many of These mocking Frameworks depend on Castle.Core
* If you're mocking against EntityFramework 6 you may want to consider the [EffortProject](https://www.nuget.org/packages/Effort.EF6)
* For EntityFramework 7 there is a new [InMemory](https://www.nuget.org/packages/Microsoft.EntityFrameworkCore.InMemory) provider available that can be used for testing
* Another option is to use the Microsoft Fakes Framework that is available in the paid versions of Visual Studio

## Cross browser testing
* [BrowserStack](https://www.browserstack.com)
* [Sauce Labs](http://saucelabs.com)
* [CrossBrowserTesting](https://crossbrowsertesting.com)
* [BrowserShots](http://browsershots.org)

