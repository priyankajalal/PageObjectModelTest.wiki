                                                  # Important Notes on POM

## 1.@CatcheLookup
### Interview Question: How to increase the script performance?
This is available in in Selenium and adding this to the element in the script will store the particular element in a cache memory.So everytime when this element is required it will be picked up from the memory and not from the Browser Page or HTML DOM. This will increase the speed and performance of the script.
It is a good practice to use @CatcheLookup BUT if the page gets refreshed or some DOM property got changed at the runtime then the element in cache memory will get Staled or Disturbed .In this case it will give "**Staled element Exception**".
So it should be used only when we are sure that the element wont get changed at all. 

## 2.WebDriver Fire Event
This is used to generate Selenium action logs.Just add WebEventListener class to the Utility package.This class contains many methods which will give proper console logs.Whenever any action like click(), sendKeys() etc are performed it will properly write on the log that what all happened in the script. This is important for Tracking purpose, which can be done from console.It also throws an error if any exception is encountered and can be customized to take screenshots whenever any exception comes.

