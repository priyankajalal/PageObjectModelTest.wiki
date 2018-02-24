
                                                  # ### Important Note of POM
## ## 1.@CatcheLookup
### # # Interview Question: How to increase the script performance?
This is available in in Selenium and adding this to the element in the script will store the particular element in a cache memory.So everytime when this element is required it will be picked up from the memory and not from the Browser Page or HTML DOM. This will increase the speed and performance of the script.
It is a good practice to use @CatcheLookup BUT if the page gets refreshed or some DOM property got changed at the runtime then the element in cache memory will get Staled or Disturbed .In this case it will give "**Staled element Exception**".
So it should be used only when we are sure that the element wont get changed at all. 

