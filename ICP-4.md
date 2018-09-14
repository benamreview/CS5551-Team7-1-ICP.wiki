### Team Details:

### Name: Duy Hoang Ho Class ID: 16

### Partner Name: Rishita Chowdary Bobba Class ID: 4

# Objective:
To build a basic Android application that performs language translation via 3 inputs from users: original language, the desired sentence/paragraph user wants to translate, the desired target language that the user wants to translate to. The user will be able to choose from one of the provided languages within the lists. 
# Approach:
The application contains two main features that are separated into two main activities:
- User Authentication: This is mainly offline validation of identity. User will be prompted to provide the username and password in order to proceed. If not matched, the page will not continue. Afterwards, users are able to log out from their current session once they have finished.
- Translation: With the availability of an Internet connection, Translation will happen under the help of the Yandex API which will be called once every time the user inputs his desired languages as one of the provided options of the drop-down menus such as "English", "French", "German", etc... along with his texts. Next, The API will return a JSON file that will be processed and extracted further for data presentation. For this ICP, the key and username of the developer account for Yandex API has been pre-coded, so there was no need for me to go online and register for another free account.
## Screenshots:
This is the predetermined list of 8 languages in total. Users are able to use any one, or two languages as his options for the translation session. This list is located in the strings.xml where all the names, displays, and other presentation resources are located. Strings.xml help smoothen apps that are written in multiple languages such as English, French, or others.
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture.PNG)

This is the layout of the main page (content_translate.xml). Due to a hard time adjusting widgets and buttons' location with the Linear Layout, I decided to switch to the RelativeLayout that provides more flexibility in positioning one element to another. This layout has been modified to contain 2 more drop-down menus in form of spinners.
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture2.PNG)

This function is contained within the LoginActivity where the user authentication takes place. The main flow is if the user enters "DuyHo" as username and "CS5551" as password, he will proceed successfully. Otherwise, he will be prompted to enter again.
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture3.PNG)

Partial list of Variables needed for the translating activities (global only)
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture4.PNG)

Definition and Declartion of the 2 spinners that help construct a drop-down menu. inputLang/outputLang and inputLangID/outputLangID will help determine user choice and its short form. ID is the index in the specified list of languages in the strings.xml. 
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture5.PNG)

This is the corresponding array for the language array in the strings.xml. English will pair with en, French will pair with fr, and so on. getURL is the dynamic link that will be used to call the API directly. The values extracted from the shortLangs will be used as parameters in this URL.
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture6.PNG)

LogOut function: a much simpler version of the authentication method, due to lack of actual validation of username and 
passwords.
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture7.PNG)

Demo of the working Application: 2 dropdown menus, 2 textboxes for input and output.
![](https://github.com/benamreview/CS5551-Team7-1-ICP/blob/master/ICP-4/Capture8.PNG)

# Code Explanation:
This ICP revolves around the concept of using API and enforcing local authentication for user-login. API is really important nowadays because it provides accurate information and real-time accessibility, therefore databases are always on-the-go, updated, and maintained properly. The use of made-up data and other forms of data population will only serve as demo and presentation only before it can be taken as seriously as a professional and functional app.

Therefore, with the format to call the API, users can program their application to make their URLs as dynamic as possible in order to provide variety and flexibility within each and every call. Therefore, the URLs for this application will take in 3 main parameters:
- inputShortLang: this variable is extracted indirectly from the user via the inputLang variable which is a full form of the languages such as English, French, Chinese, German. Users will not be familiar if the languages are displayed as zh, ru, ja, es,...
- outputShortLang: this is also retrieved via the outputLang variable from the user
- sourceText: main text from user, in forms of words, sentences, or even paragraphs.

Arrays also really help construct the logic of the application as it stores the indices for fast and instant accessing of variables once we know the exact index id.

RelativeLayout plays the role of easier position of contents and elements instead of LinearLayout (personal experience). I was able to rearrange the elements in a neater way compared to the linearlayout default way. 

Spinner plays the role of constructing dropdown menus. In order for spinners to work, we need an adapter that takes in the list from the strings.xml and attach to the spinner. How the spinner will react depends on the method that comes after it (the onItemSelectedListener method). This method will have two default functions (onItemSelected and onNothingSelected) that specifies two main scenarios that could happen to a dropdown menu. I mainly focused on the first one because we only care about what language the user chooses so that we can send the information down the line to the translateText() function for more sophisticated processing such as API calling, and UI display.

Authentication comes with 2 main variables: username and password (which is censored for privacy using input_type from the content_login.xml). The Authentication is one-to-one and straightforward with no extra salting or hashing to provide simplicity for the app.

# References:

Google Android Tutorial and Resources

Tutorial Source Code

Youtube videos on how to create a dropdown menu for Android Studio

# Bonus Content:

Difference between the different layouts:
LinearLayout allows you can align your objects/elements in a linear way (vertical or horizontal), rows or columns only

RelativeLayout bases your view on the relationship/relative position between parents and children, provides a little more flexibility with drag and drop function.

ConstraintLayout is a combination of LinearLayout and RelativeLayout because it has the relative positioning and also the layout_weight within each element.

FrameLayout: stacking of child elements on top of another. Size is determined by the largest element.