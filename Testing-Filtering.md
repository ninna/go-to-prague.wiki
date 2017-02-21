    Given a search with a total of 40 results and 10 results that cost more than 800 €  
    When filter for maximum price is set to < 800 €  
    Then the 10 results that cost more than 800 € are not shown in the result list  
    Then the 30 remaining results are shown in the result list 

    Given a search with a total of 10 results that costs more than 800 € for search  
    When filter for maximum price is set to < 800 $  
    Then the result list is empty   

The two tests that are written here would be enough to verify that the logic for sorting works. It could be motivated to add the other sorting algorithms as well, but since they are all implemented in backend (and tested there) it will not add that much more value.