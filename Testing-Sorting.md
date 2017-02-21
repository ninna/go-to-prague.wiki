    Given a user performs a search with 10 results for search
    When sorting by cheapest is selected
    Then the results are sorted by price in ascending order
    Then the summary shows the price and duration for the top result

    Given a user performs a search with 10 results for search
    When sorting by fastest is selected
    Then the results are sorted by duration in ascending order
    Then the summary shows the price and duration for the top result

    ... and so on
The two tests that are written here would be enough to verify that the logic for sorting works. It could be motivated to add the other sorting algorithms as well, but since they are all implemented in backend it will not add that much more value.