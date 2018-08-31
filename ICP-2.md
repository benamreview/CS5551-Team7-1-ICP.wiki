Team Details:
- Name: Duy Hoang Ho
Class ID: 16
- Partner Name: Rishita Chowdary Bobba
Class ID: 4

Objective:
- To build a single page application with the Bootstrap framework that takes 2 inputs (State and City) from user and produce a weather report based on the provided input. E.g: Kansas City, MO or Kansas City, KS or Sacramento, CA. The weather report should only provide the weather prediction that is extracted and retrieved from the wunderground API for the next five hours from the current time.
Approach:
- Create the two text fields that are ready for input from users. 
- Reuse the template and its content (such as named variables and other naming convention) from the weather.html and modify accordingly. For example, since the weather report is now required to be more extensive and detailed, it should not be stored solely in a text variable, but instead an array of variables (strings) for easy indexing and retrieval.
- Modify the hard-coded API URL to dynamic (which changes upon the user's input as well) to easily retrieve the weather forecast from different cities and states. 
- Store the data (in JSON format) to a variable named "data" and access its variables using the "." method and array indexing in which [0] means first item. Each of the item will contain the FCTTime variable which denotes the time of the forecast (such as 19pm and 20pm). 
- The required extent of the prediction is 5 hours, therefore it is necessary to limit the loop from 0-4 only. With each item, the getWeather function will extract the time, temperature, weather, and the weather icon URL to store on each separate array of their own (time[], temp[], weather[], icon[]). The icon is displayed immediately below the temperature and time of the location.
Input: State code (2 letters)
Output: A weather report of the next 5 hours with visual representations (icons)
Screenshots:
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-2/Capture.PNG)
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-2/Capture0.PNG)
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-2/Capture1.PNG)

Code Explanation: blended with the approach section above and also commented upon the submitted HTML file as well. The main logic of the exercise is the loop through the information provided in the JSON format of the wunderground API and process them and display to the application.
Conclusion: the webpage works in my browser. Hopefully it will not create any compatability issues on anybody's sides. You can find the link to the weather2.html file here: https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-2/weather2.html

References: some examples on array, array indexing from W3school to understand fundamentals of Javascript, templates and demos from the source code provided on the Google Spreadsheet (Array.html, weather.html, and Direction.html)
