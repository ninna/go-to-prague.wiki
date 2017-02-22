# Test plan for Result page
## Assumptions
I assume that the functionality is thoroughly tested in lower layers. My main focus here is to test that the different features work well together and display one consistent state. In a real scenario I would need to have full knowledge of the requirements, but for now I am just testing the application as if the current state would be the accepted.

## What to focus on
Three of the components on the result page control the search, and two of them present the result (see [components to test](Components-to-test)). The main thing to test here is that the two components that display the result are showing two views of the same result, which is defined by the three search components, search panel, filter column and priority panel. 

The search is most important, but sorting and maybe filtering needs to be checked as well. Other things to tests are the non-functional requirements. There are of course thousands of other things that must be correct but, these things might not need to be included in an automatic test. Sure, it is important that the numbers and the formatting are correct, but usually that logic is provided by some framework and if so, we can rely on this third party solution.

Read more about [priority](Priority) and what test cases that could make sense when testing [search](Testing-Searching), [sorting](Testing-Sorting), [filtering](Testing-Filtering), [performance](Testing-Performance) and [load](Testing-Load).