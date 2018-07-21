# Design Doc: Professional Tone and Translation 
**Author:** Alisha Nanda

**Last Updated:** 2018-06-21 

## **Objective** 
Given that the audience is using this chat app for business and professional purposes, the objective of this feature is to check for professional tone in messages and translate conversations between users of different origins.


## **Background**
The chat app that this feature is building on is available [here](https://alisha-imhere.appspot.com/). The first feature will monitor users’ messages for unprofessional tone, including inappropriate language and excessively negative sentiments, using sentiment analysis. 

* _Inappropriate Language:_ The use of profanity in a business environment. 
* _Excessively Negative Sentiments:_ The use of derogatory words in conversation and words that have a negative connotation. Examples include “garbage”, “depressed”, “arrogant”, and “hate”.

The new feature will also include translation for conversations between two users of different origins, a frequent occurrence in the business world.

## **Overview**
The user can press a “Check Tone” button on the text bar before sending their message that checks their message’s language and warns of unprofessional tone. A future goal is to have a list of suggestions for improvement appear if suggestions for such a message exists. To add to the business aspect of the app, the new feature will also include translation for conversations between two users of different origins, a frequent occurrence in the business world. The goal is a conversation that would appear in the first user and second user’s languages on their respective screens, rather than having the same message appear twice in a row in the two different languages. Finally, the check ability will be available for users of all languages to tie into the translation element. 

![Prototype Suggestions](https://i.imgur.com/HP5fpuo.png)
![Conversations UI with Dropdown Language List](https://i.imgur.com/w452DOQ.png)

## **Detailed Design**
### **API Configuration**

**Cloud Translation API**

Documentation found [here](https://cloud.google.com/translate/docs/reference/libraries). 
1. Add the following code to pom.xml file.
```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>google-cloud-translate</artifactId>
  <version>1.31.0</version>
</dependency>   
```
2. Create a service account key in the GCP console and download the resulting JSON file.
3. Add an environment variable to PATH called GOOGLE_APPLICATION_CREDENTIALS and set it to the path to the JSON file. The path should look something like "C:\Users\username\Downloads\[FILE_NAME].json".


**Cloud Natural Language API**

Documentation found [here](https://cloud.google.com/natural-language/docs/quickstart-client-libraries#client-libraries-usage-java). 
1. Add the following code to pom.xml file.
```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>google-cloud-language</artifactId>
  <version>1.31.0</version>
</dependency>
```
**Note:** Only do Steps 2 and 3 once for both APIs, using one json file.  

2. Create a service account key in the GCP console and download the resulting JSON file.
3. Add an environment variable to PATH called GOOGLE_APPLICATION_CREDENTIALS and set it to the path to the JSON file.

### **Checking for Tone**

**Check Button**

The check button will be positioned below the text editing box. When clicked, the button will send a request to a `NaturalLanguageProcessing` class that carries out the checking. I also plan on adding automatic checking when the enter button is pressed in the future, but for now, a button will suffice.

**Sentiment Analysis**

_Checking Sentiment_

A new class called `NaturalLanguageProcessing` will perform all of the checking. A method _checkSentiment_ that takes in a Message and User will use Google Cloud’s Natural Language API to run a sentiment analysis on the Message, giving an int score representing the sentiment value of the overall Message. 

```java
public static boolean checkSentiment (Message msg, User user){}
```

A sample code snippet to do so:

	`language.analyzeSentiment(text).getDocumentSentiment()`

It then checks it against a series of parameters, returning a boolean indicating a professional tone or unprofessional tone. A score of -0.25 to -1 suggests a negative tone and returns false, while anything higher than -0.25 returns true. In the future, I may look more deeply into more checks for professional tone.

_Returning the Suggestions_

The boolean returned by checkSentiment will be passed to another method called `offerSuggestions`, along with the original Message. 
```java
public static ArrayList<String> offerSuggestions(boolean bool, Message msg){}
```

Should the boolean equal false, the method will return a list of any suggestions it can find. Otherwise, the original Message will be returned. To generate the list of suggestions, when the method is invoked with a false boolean, the original Message will be added to a Suggestions table in the Datastore with attributes Original Message, New Message, and Sentiment. At first, no suggestions will be available, but as users begin editing their messages to fix tone and click the check button again, the table will be updated with the New Message associated with the Original Message and record the sentiment value of this New Message in the Sentiment attribute. To match the New Message to the Original Message, the `offerSuggestions` method will track when the boolean changes from false to true; at this point, the Message argument will be added to the New Message column. In the future, I may analyze the Message and New Message more deeply, checking that salience and syntax are similar, to ensure that the New Message does in fact replace the original Message.

![Checking tone of message](https://i.imgur.com/DLH5gc4.png)

### **Translation**

**Translating the Conversation**

To translate the conversations, users will be asked for their language preference (with English as the default) on their profile page. Each Message will be stored in a variable number of tables in the Datastore, one for each language that users of the app are using. When the jsp file is run, it will choose the table to use for representing Messages by looking at the User’s language preference (another attribute to the User object). A translate method in the `NaturalLanguageProcessing` class will take in a Message and User and use Google Cloud’s Translate API to translate the Message into the appropriate language for the User, then add the translated Message to the corresponding table or create a new table if a table for the language does not exist yet. The tables will be labelled as “Messages-[language],” for easy searching. 

```java
public static void translate(Message msg, User user){}
```

A sample code snippet:
```java
Translation translation =
        translate.translate(
            text,
            TranslateOption.sourceLanguage("en"),
            TranslateOption.targetLanguage("ru"));
```

**Checking for Tone with Translation**

Tone will be checked in the English translation of Messages. Should a User choose to check their message, the corresponding message in the Messages-English table will be accessed (the same index as the original Message) and checked for professional tone using the above check methods. 

![User chatting in English](https://i.imgur.com/yiX1aLI.png)
![With user chatting in Spanish](https://i.imgur.com/7xwuWvT.png)

## **Caveats** 

Things to watch for in creating this feature include making sure to put messages in the User’s native language in the activity feed as well and how to deal with an empty list of suggestions. Something else to look out for is the possibility that the User simply deletes their Message and writes something completely different, rather than just changing their original Message, when inputting the new message into the table. This, as mentioned above, will require additional analysis that I may add later, but for now, I am assuming they are changing their original Message every time. I am not attempting to translate the entire app at this time, as it is beyond the scope of the Conversations tab that I am trying to focus on. I am also avoiding deeper NLP until I finish a barebones feature to focus on function before I focus on the more mathematics-centered problems. 
