1. Clean automation code. Your automation code will be more readable if you get the attribute's locator by ID instead of getting it by XPath or CSS selectors.
1. In some cases, it's inevitable to find an element by ID, but if you create a XPath with the ID element, this XPath will be more robust.
1. Fastest way to locate elements on page because selenium gets it down executing document.getElementById().
1. Fragility in UI tests is hard to manage, so other issues might also need to be resolved before you see the benefits of adding IDs. This point can achieve everybody's confidence in the team aboutautomated tests.
1. Best discussions and articles about this subject can be found here:
   1. [Good practices for thinking in ID and Class name by Google.](https://google.github.io/styleguide/htmlcssguide.html#ID_and_Class_Naming)
      1. Google's HTML code has ID's with some_id and also with some-id. I believe that the two one is correct. It must be chosen one way to follow and make the code readable. 
   1. [Is adding ids to everything standard practice when using selenium](https://sqa.stackexchange.com/questions/6326/is-adding-ids-to-everything-standard-practice-when-using-selenium)
   1. [Which is the best and fastest way to find the element using webdriver by xpath](https://stackoverflow.com/questions/11777694/which-is-the-best-and-fastest-way-to-find-the-element-using-webdriver-by-xpath)