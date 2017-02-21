    When a user performs a search with 0 results for search
    Then the result tab is inactive
    Then the summary is inactive

    When a user performs a search with 10 results for search
    Then the result list displays ten result
    Then the result list has no pages

    When a user performs a search with 11 results for search
    Then the result list has two pages
    Then the result list on page two has one result

    When a user performs a search with loads of results //loads here can be maybe 1000?
    Then the result list has several pages
    Then the loading of the results are done in background

The purpose of these test would be to test that 
- the result is updated for every new search
- the new results are presented to the user
- the paging works as expected (10 and 11 are hardcoded in my example, but could be dynamically defined)
- a huge number of results can be processed and presented
- the page behaves as expected when there are no results to present
