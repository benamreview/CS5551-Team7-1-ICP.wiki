Team Details:

**Name: Duy Hoang Ho Class ID: 16**

**Partner Name: Rishita Chowdary Bobba Class ID: 4**
## **Objective:**

- To build a mash-up application with the Bootstrap framework that takes a food input type from user and display relevant information such as number of Calories, serving size in Grams, and also speaks the searched keywords outloud to the speaker. The information is retrieved from the Nutritionix API, and the Text-To-Speech Action is done using the Watson's Text-to-Speech Technology.

## **Approach:**
- Because these API cannot be accessed without a registered account, a developer will need to create an account and register for a free plan for both services. 
- For Nutritionix, it is important to get the user-id and api-key to include in the URL so that it will be able to authenticate and return valuable information in JSON format.
- For IBM Watson, a developer will need to register for an account and also a preferred service from their variety of services (including Speech-to-Text and Text-to-Speech). Afterwards, he/she can visit the dashboard to retrieve the account credentials and use it for API calls.
- When two services are ready to use, they will be incorporated in the Javascript Code, which defines the behavior of the web application, mainly in the home.js where all the logic will happen.


**## Screenshots:**

Home Screen:
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture.PNG)
Search Bar:
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture1.PNG)
Food Stats Report with Calories and Serving Size in Grams (Whole Chicken):
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture2.PNG)
Food Stats Report with Calories and Serving Size in Grams (Fried Rice):
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture3.PNG)

## **Code Explanation:** 
In a nutshell, the main logic of this mashup application is to retrieve information from the Nutritionix API and retrieve an audio file from IBM Watson's Text-to-Speech API using 1 input keywords from the user. Therefore, there are two main URLs, provided in the ICP sheet. The main files to be modified are home.js and home.html where one determines behavior and the other determines the display layout of the webpage. 

For the first API, it is important to note that it returns the JSON format, which needs extracting and processing from the controller. This process is taken care of in the lookupFood() function of the homeController, which stores data from API in a variable named data1 and use it as an array for easy indexing and information retrieval. Two main variables to take away from this is calories and nf_serving_weight_grams from the API call. They are stored in {{calories}} and {{serving}} variables to display in home.html file. 

For the second API, we need to create an additional audio element <audio></audio> to play the file. The URL used to call the API acts as the primary source for the file, however it cannot be alone as a supported element is needed. However, the source can vary based on the user input; therefore, it is best to make it {{audiosrc}} as well because it is highly subject to change based upon a new search. A notable thing with html audio element is that it will need to be loaded, or reloaded, every single time a new source is added. In other words, it needs the load() method before the play() method. Otherwise, the first source will be played all the time if the load() function is not place beforehand. The audio will be contained and played within the child controller, named newController, for the independent and more organized development approach and possible scaling in the future. 

_The child controller of the application is declared. This is created for improved separation of concern. This child controller will handle audio API_
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture4.PNG)
_lookupFood() function which calls the Nutritionix API and extracts information from the JSON output_
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture5.PNG)
_The inside (definition) of the child method. It has a wrapper function and the primary function that does the audio play and loading._
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture6.PNG)
_Display of variables in the HTML file. One for calories and one for serving size in grams_
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture7.PNG)
_This makes sure that every time the button is clicked, the lookupFood() method defined within the home.js homeController is invoked and executed._
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-3/Capture8.PNG)


## **References:**
- W3Schools lessons on tags, audio elements, array indexing, Angularjs controllers, and CSS layouts. 
- Template from TutorialIII is reused for displaying and formatting purposes. Only the main and required materials are changed for the purpose of the ICP. The rest (css, font, format, button layout, icons, etc...) are kept original.
- API licenses and permissions from Nutritionix and IBM Watson's Text-to-Speech API