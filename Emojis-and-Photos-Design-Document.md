# Emojis and Photos in Chat

_Status: Third Draft_

_Author: Rebecca Ruvalcaba_

_Last Updated: 2018-07-20_

⚡️ - work in progress   |   💡 - stretch goal   |   💯  - completed

## Objective
The emoji and photo chat features will allow IMhere! users to send more than just plain text in chats. Emojis will be able to be sent and viewed by users through the emoji’s alias typed in the message. Photos will be able to be included from a link and sent to the chat. 

## Background
### Emojis 💯 
Emojis will be able to be sent through the chat’s text box as the emoji alias, for example `:turtle:` will become 🐢. This feature is implemented and working at http://bex-imhere.appspot.com/chat/emojis_heaven. 

A list of emojis and their aliases can be found here: https://github.com/vdurmont/emoji-java#available-emojis. 

#### Special Single Emoji Display 💯 

If a single emoji is sent through a message, it will display at 250% of the original emoji size.

### Photos 💡⚡️💯 
There will be a button available for users to click to provide the link to their photo. Ideally this feature would also include the ability to upload a photo. Once clicked, the user will be prompted to choose whether they would like to upload the photo from the computer or take a photo using their webcam (filters included!). The user will also be able to view all photos shared in a chat conversation by pushing the blue arrow button next to the chat name.

#### Input Photo Link in Message 💯 
A link to a photo may be included in a message as long as it is a valid URL and valid image URL. The user may click the camera button to include “photo link: ” in the text box where they can then include the link to their photo. Multiple photos may be sent through a message and users may also include emojis, text, or style text within the message. An invalid photo link will simply display as a link. To include an image through a link, the link must be preceded by “photo link: ” to display properly.

#### Upload from computer ⚡️ 
A file can be uploaded from the computer using JSP. The file uploaded will be sent to cloud storage with a particular path. Once uploaded, the file will be able to be sent to the chat as a message.

#### Take a photo 💡 
The user will be able to take a photo and send it in chat. The photo can be captured using HTML5 getUserMedia() in a JSP file. Once captured and uploaded, the file will be able to be sent as a message in chat. Any photo taken on the computer can be edited with various filters before it is taken and sent to chat.


Here are various examples on how getUserMedia() can be utilized in capturing photo and video: https://www.html5rocks.com/en/tutorials/getusermedia/intro/. 

#### View Shared Photos 💡 ⚡️ 
A page will be available displaying the shared photos sent in the chat. The photos can then be downloaded to the user’s computer from the shared photos page.

## Overview
The emojis will be parsed within ChatServlet.java using the [vdurmont/emoji-java](https://github.com/vdurmont/emoji-java) library. To find if the message is composed of a single emoji, a method will be called to return whether the message is a valid emoji or not.

The photos included by link will be sent to a method in ChatServlet.java to extract the link of the photo. Tests in other methods will be run to make sure the link is both a valid URL and a valid image URL. The method will allow for the photo link message to also have text and emojis, and for there to be more than one photo linked if desired.

The photos uploaded from computer will be uploaded to the cloud storage bucket and sent to a specific path through the chat.jsp file. Once a photo is uploaded the photo will be passed into the message text box as an image url to be sent to the chat.

The photos taken on the spot will be screenshots from webcam video on chat.jsp using getUserMedia(). The user will have the option to take a photo, and if they choose to do so they will be shown their webcam live feed and can snap a photo from that. Once a photo is captured, the user will have the ability to retake the photo or upload it. Once uploaded the photo will be passed into the message text box as an image url to be sent to the chat.

The shared photos page will grab all image links sent through chat messages and display in a dual-column order on the page.

## Detailed Design
### Emojis in ChatServlet.java
The emojis will be displayed in the chat after the user’s message has been successfully sent. The emojis can be sent as their own message or be included in a message with text and style. All the user has to do is type an alias within colons, such as :cat:, and the desired emoji will be displayed in the message.

ChatServlet.java is parsing the alias to unicode, and then parsing the unicode to html in order to display in the chat messages. This is parsing is being done using the [vdurmont/emoji-java](https://github.com/vdurmont/emoji-java) library.

![emojis being displaying in chat messages](https://www.dropbox.com/s/tbcm4us928gt5p8/imhere%20chat.png?raw=1)

_First look at emojis displayed in a chat conversation called emojis_heaven._

#### Special Single Emoji in Message
A message in chat displaying a single emoji will not display as all other messages in chat. If a message only contains a single, valid emoji, then the emoji will be displayed at 250% of the original size. A method in ChatServlet.java will take in the message as a parameter, and if found to be a valid, single emoji the emoji will be displayed with a <span> tag styled at 250% size.

![special single emoji is bigger](https://www.dropbox.com/s/q8pe0enpycukh7m/Screen%20Shot%202018-07-20%20at%206.34.55%20AM.png?raw=1)

_Large single emojis vs. regular size emojis in chat messages._


### Adding a Photo to a Chat Message
The chat.jsp page will have a button next to the message text box. The button will be a simple line art of a camera, signifying it is the photo upload button. Once the button is clicked on, a box will pop up prompting the user to either upload a photo from their computer or take one using their webcam.

![photo upload button](https://www.dropbox.com/s/0h5y13aejva8iiu/Screen%20Shot%202018-07-20%20at%207.00.11%20AM.png?raw=1)

_camera button icon, [source](http://www.fontawesome.com)._


![Camera button being displayed next to message text box.](https://www.dropbox.com/s/1kx50fflrmkx2bz/Screen%20Shot%202018-07-20%20at%207.06.34%20AM.png?raw=1)

_Camera button being displayed next to message text box._

#### Linking the Photo in Message
A photo may be linked in the message itself after the camera button is pressed. The camera button will add on to the text field input and automatically the cursor will sit at the end of the textbox’s input ready for a link to be pasted. A photo linked will only appear as a photo if it is a valid URL, a valid image URL, and is preceded by “photo link: ”, which is exactly what the camera button helps the user out with.

![highlighted text both with photo link input](https://www.dropbox.com/s/nehfgiv6baq1mr5/Screen%20Shot%202018-07-20%20at%207.06.48%20AM.png?raw=1)

_Camera button being displayed next to message text box after being pushed._

#### Sending the Photo Uploaded
Once the photo is uploaded to the cloud storage bucket, the link to the photo will be sent through the message box. The Message class will have a new property identifying a photo message and will include the image link in a <img> tag to show up along with other messages in the chat.

#### Taking a Photo using Webcam
A photo can be taken using HTML5’s getUserMedia() in the chat.jsp file. The user’s live video will be displayed on the chat page and will have an option to click through filters before the photo is taken. Once the shutter button is clicked the user can essentially take a screenshot of the video being displayed on the page. If the photo is good, the user can continue so the screenshot will be saved in a particular path to be inserted into the message as a link, which then follows the same concept as uploading from the computer at this point. If the screenshot is not a good photo, the user can choose to take another photo and will be taken back to their live video.

![example of chat displaying the options of uploading a photo from the computer or taking a photo](https://www.dropbox.com/s/sjk54kryyppv32t/chat_with_upload_options%20%282%29.jpg?raw=1)

_Original concept of how the user will be prompted to decide between uploading from the computer vs taking a photo._

#### Displaying shared photos 
Once a photo is shared in a chat conversation it will be viewable on the shared photos page of that specific chat. A blue chevron arrow button displayed next to the chat name will take the user to the shared photos page once clicked. Users can save photos to their own computer from the page and go back to the chat conversation by clicking the arrow back.

![button to shared photos page](https://www.dropbox.com/s/exaj4zt36ldnh5g/Screen%20Shot%202018-07-20%20at%207.00.36%20AM.png?raw=1)

_The blue arrow next to the chat name allows the user to access the shared photos page._

![button to shared photos page on hover](https://www.dropbox.com/s/cs7vtzvbw2nij6z/Screen%20Shot%202018-07-20%20at%207.00.47%20AM.png?raw=1)

_The same blue arrow to go to the shared photos page when user hovers over arrow._

![example shared photos page](https://www.dropbox.com/s/yafp7qm2x6jaq0z/Screen%20Shot%202018-07-20%20at%207.29.41%20AM.png?raw=1)

_The shared images will be viewable on a grid system. The users will be able to save images and go back to chat by clicking the reversed blue arrow._

## Caveats
The images will not be able to be saved to the local folder, since that only works on a local server. To keep the images logged they need to be saved to a cloud storage bucket.

There are many ways the live feed from the webcam could be obtained, including using a library that wraps OpenCV for Java or using pure JavaScript. The simple way to take a photo and use it in a message will be to just grab it from the user right then and there to send within the message. getUserMedia() seems like it should do the trick, if not then the java library [sarxos/webcam-capture](https://github.com/sarxos/webcam-capture) also seems promising.
