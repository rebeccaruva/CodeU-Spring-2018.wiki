# Design Doc: Professional Tone and Translation 
**Author:** Alisha Nanda

**Last Updated:** 2018-07-20 

## **Objective** 
Given that the audience is using this chat app for business and professional purposes, the objective of this feature is to check for professional tone in messages and translate conversations between users of different origins.

## **Background**
The chat app that this feature is building on is available [here](https://alisha-imhere.appspot.com/). The first feature will monitor users’ messages for unprofessional tone, including inappropriate language and excessively negative sentiments, using sentiment analysis. 

* _Inappropriate Language:_ The use of profanity in a business environment. 
* _Excessively Negative Sentiments:_ The use of derogatory words in conversation and words that have a negative connotation. Examples include “garbage”, “depressed”, “arrogant”, and “hate”.

The new feature will also include translation for conversations between two users of different origins, a frequent occurrence in the business world.

## **Overview**
The user can press a “Check Tone” button on the text bar before sending their message that checks their message’s language and warns of unprofessional tone. A future goal is to have a list of suggestions for improvement appear if suggestions for such a message exists. To add to the business aspect of the app, the new feature will also include translation for conversations between two users of different origins, a frequent occurrence in the business world. The goal is a conversation that would appear in the first user and second user’s languages on their respective screens, rather than having the same message appear twice in a row in the two different languages. Finally, the check ability will be available for users of all languages to tie into the translation element. 

_Prototype Suggestions_
![Prototype Suggestions](https://i.imgur.com/HP5fpuo.png)

_Conversations UI with Dropdown Language List_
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

### **Checking for Tone** NOT ALWAYS ACCURATE

**Check Button**

The check button will be positioned below the text editing box. When clicked, the button will send a request to a `NaturalLanguageProcessing` class that carries out the checking. 

**Sentiment Analysis**

_Checking Sentiment_

A new class called `NaturalLanguageProcessing` will perform all of the checking. A method `checkTone` that takes in a String will use Google Cloud’s Natural Language API to run a sentiment analysis on the text, giving an int score representing the sentiment value of the overall Message. 

```java
public static String checkSentiment (String text){}
```

A sample code snippet to do so:

	`Sentiment sentiment = language.analyzeSentiment(text).getDocumentSentiment()`

It then checks the score against a series of parameters. A score of -0.4 to -1 suggests a strongly negative tone and returns "Please consider re-phrasing. This may not come across as professional.", while anything higher than -0.4 returns "Sounds professional!". In the future, I may look more deeply into more specific/targeted checks for professional tone.

_Returning the Suggestions_ **TODO**

If the score is between -0.4 and -1, `checkTone` will call another method called `offerSuggestions`, passing the text and the score. 
```java
public static ArrayList<String> offerSuggestions(String text, int score){}
```

The method will return a list of any suggestions it can find. To generate the list of suggestions, the original text will be added to a Suggestions table in the Datastore with attributes Original Message, New Message, and Sentiment. At first, no suggestions will be available, but as users begin editing their messages to fix tone and click the check button again, the table will be updated with the New Message associated with the Original Message and record the sentiment value of this New Message in the Sentiment attribute. 

To match the New Message to the Original Message, the `offerSuggestions` method will track when the score is greater than -0.4; at this point, the Message argument will be added to the New Message column. In the future, I may analyze the Message and New Message more deeply, checking that salience and syntax are similar, to ensure that the New Message does in fact replace the original Message. The Message object will have a new attribute suggestions, a list that stores Suggestion objects. Suggestion objects store the text and the number of uses of the text, which increments as the text is used. The top 3 most used suggestions will be shown on the page.  

_Checking tone of message_
![Checking tone of message](https://i.imgur.com/DLH5gc4.png)


### **Translation**

**Translating the Conversation**

To translate the conversations, users will be able to choose their language preference (with English as the default) on the "Conversations" page. Each Message will be stored in a set number of columns in the Datastore, one for each language that users of the app can use, named "message-[language]". Right now, this is limited to a few languages widely used in the business world, but can be easily scaled. The mappings of full language name and short name will be stored in a class called `LanguageDictionary`. Simply add a mapping to the class to increase the number of languages. 

When the jsp file is run, it will choose the String to use for representing Messages by looking at the User’s language preference (another attribute to the User object). The Message object also has a HashMap attribute that maps language to message translation, and `getTranslation` and `addTranslation` to get and add translations to the HashMap.

Here is a code sample of storing the HashMap in the database:
```java
HashMap<String, String> translations = (new LanguageDictionary()).getDict();
String property = "";
// adds columns for each language and puts values from map into columns where exist
for (String key : translations.keySet()) {
  property = "message-" + key;
  if (message.getTranslation(key) != null)
    messageEntity.setProperty(property, message.getTranslation(key));
  else {
    messageEntity.setProperty(property, null);
  }
}
```
A translate method in the `NaturalLanguageProcessing` class will take in a String, sourceLanguage,and targetLanguage and use Google Cloud’s Translate API to translate the text into the appropriate language for the User, then add the translated Message to the HashMap in the correct Message object. The tables will be labelled as “messages-[language]” in the Datastore for easy searching. 

```java
public static void translate(String text, String sourceLanguage, String targetLanguage){}
```

A sample code snippet:
```java
Translation translation =
        translate.translate(
            text,
            TranslateOption.sourceLanguage("en"),
            TranslateOption.targetLanguage(targetLanguage));
```

A snippet of the Message table in the Datastore:

![](https://i.imgur.com/bdAEdQ3.png)

**Checking for Tone with Translation**

Tone will be checked in the English translation of Messages. Should a User choose to check their message, the corresponding message in the messages-en column will be accessed and checked for professional tone using the above check methods. 

_User chatting in English_
![User chatting in English](https://i.imgur.com/yiX1aLI.png)

_With user chatting in Spanish_
![With user chatting in Spanish](https://i.imgur.com/7xwuWvT.png)


## **Caveats** 

**Warning:** These APIs are slow to start, but once you start checking and translating often, things process quickly.

Things to watch for in creating this feature include making sure to put messages in the User’s native language in the activity feed as well and how to deal with an empty list of suggestions. Something else to look out for is the possibility that the User simply deletes their Message and writes something completely different, rather than just changing their original Message, when inputting the new message into the table. This, as mentioned above, will require additional analysis that I may add later, but for now, I am assuming they are changing their original Message every time. 

I am not attempting to translate the entire app at this time, as it is beyond the scope of the Conversations tab that I am trying to focus on. I also think the chat feature is most important for translation. The rest is easy once this part is implemented. I am avoiding deeper NLP as well until I finish a barebones feature to focus on function before I focus on the more mathematics-centered problems. 

## **For Developers: Configuring for Devserver**

To change the code in this repo or host it in localhost, there are a few steps you must take:

1. Search in start menu "environment variables" -> click on "edit system environment variables" -> click "environment variables" in "advanced" tab
2. In User variables click "New" -> Name = "GOOGLE_APPLICATION_CREDENTIALS", Value = path to where you plan to store IMhere.json file (contains credentials and automatically generated by code)
3. In System variables click "New" -> Name = "PRIVATE_KEY", Value = the part that says -----BEGIN PRIVATE KEY----- to the part that says -----END PRIVATE KEY\n in the IMhere.json file that was in an earlier commit (or message me for it).
4. Go to codeu -> configuration -> JsonConfiguration file. Where it says "C:\Users\alish\OneDrive\CodeU-Spring-2018\IMhere.json" replace with what you put in your value for the GOOGLE_APPLICATION_CREDENTIALS variable.
5. Last step I promise!! Right now in ServerStartupListener, there is a commented out section that calls a JsonConfiguration function that creates the file. There is also the same command in the NaturalLanguageProcessingTest. However, not all tests work currently so you may want to run -DskipTests=true, in which case make sure to uncomment the section in ServerStartupListener if the IMhere.json has not been created yet!

