# Emojis and Photos Design Doc

_Status: Draft_

_Author: Rebecca Ruvalcaba_

_Last Updated: 2018-06-08_

## Objective
The emoji and photo chat features will allow IMhere! users to send more than just plain text in chats. Emojis will be able to be sent and viewed by users through the emoji’s alias typed in the message. Photos will be able to be uploaded from the computer or taken as a screenshot from the user’s personal webcam and sent to the chat. 

## Background
### Emojis
Emojis will be able to be sent through the chat’s text box as the emoji alias, for example `:turtle:` will become 🐢. This feature is implemented and working at http://bex-imhere.appspot.com/chat/emojis_heaven. 

A list of emojis and their aliases can be found here: https://github.com/vdurmont/emoji-java#available-emojis. 

### Photos
There will be a button available for users to click to upload a photo. Once clicked, the user will be prompted to choose whether they would like to upload the photo from the computer or take a photo using their webcam.

#### Upload from computer
A file can be uploaded from the computer using JSP. The file uploaded will be sent to the server to a particular path. Once uploaded, the file will be able to be sent to the chat as a message.

Here are various examples on the basics of uploading/downloading files using JSP: https://www.guru99.com/jsp-file-upload-download.html.

#### Take a photo
The user will be able to take a photo and send it in chat. The photo can be captured using HTML5 getUserMedia() in a JSP file. Once captured and uploaded, the file will be able to be sent as a message in chat.

Here are various examples on how getUserMedia() can be utilized in capturing photo and video: https://www.html5rocks.com/en/tutorials/getusermedia/intro/. 

## Overview
The emojis will be parsed within ChatServlet.java using the [vdurmont/emoji-java](https://github.com/vdurmont/emoji-java) library. 

The photos uploaded from computer will be uploaded to the server and sent to a specific path through the chat.jsp file. This file is the one running the chat pages, and will be first to encounter user clicks to upload button. Once a photo is uploaded the photo will be passed into the message text box as an image url to be sent to the chat.

The photos taken on the spot will be screenshots from webcam video on chat.jsp using getUserMedia(). The user will have the option to take a photo, and if they choose to do so they will be shown their webcam live feed and can snap a photo from that. Once a photo is captured, the user will have the ability to retake the photo or upload it. Once uploaded the photo will be passed into the message text box as an image url to be sent to the chat.

## Detailed Design
### Emojis in ChatServlet.java
The emojis will be displayed in the chat after the user’s message has been successfully sent. The emojis can be sent as their own message or be included in a message with text and style. All the user has to do is type an alias within colons, such as :cat:, and the desired emoji will be displayed in the message.

ChatServlet.java is parsing the alias to unicode, and then parsing the unicode to html in order to display in the chat messages. This is parsing is being done using the [vdurmont/emoji-java](https://github.com/vdurmont/emoji-java) library.

![emojis being displaying in chat messages](https://www.dropbox.com/s/tbcm4us928gt5p8/imhere%20chat.png?raw=1)

_Emojis displayed in a chat conversation called emojis_heaven._

### Adding a Photo to a Chat Message
The chat.jsp page will have a button next to the message text box. The button will be a simple line art of a camera, signifying it is the photo upload button. Once the button is clicked on, a box will pop up prompting the user to either upload a photo from their computer or take one using their webcam.

![photo upload button example](https://www.dropbox.com/s/ic5az6iafzcu5ac/camera.png?raw=1)

_Example of camera button, [source](http://www.erode-sengunthar.ac.in/kaninifest2k17/index.php)._


![chat example with upload button](https://www.dropbox.com/s/w5z4zi8rezu3cpe/chat_with_upload_button.jpg?raw=1)

_Example of camera button displayed next to message text box._

#### Using JSP to Upload a Photo
The photo can be uploaded through the upload photo from computer option, which will prompt the user to choose a photo and then once the upload button is pressed will perform the action of sending the file to a particular path. The action will be through a new JSP file, for example photoUpload.jsp, which will upload the photo to the server at a path specified within the file. Once the file is in the path, the user can send the photo within the message text box, most likely as a link that will be parsed and shown as an image.

#### Taking a Photo using Webcam
A photo can be taken using HTML5’s getUserMedia() in the chat.jsp file. The user’s live video will be displayed on the chat page, and once a button is clicked the user can essentially take a screenshot of the video. If the photo is good, the user can continue so the screenshot will be saved in a particular path to be inserted into the message as a link, which is essentially the same as uploading from the computer at this point. If the screenshot is not a good photo, the user can choose to take another photo and will be taken back to their live video.

![example of chat displaying the options of uploading a photo from the computer or taking a photo](https://www.dropbox.com/s/sjk54kryyppv32t/chat_with_upload_options%20%282%29.jpg?raw=1)

_Example of how the user will decide between uploading from the computer vs taking a photo._

## Caveats
There are many ways the live feed from the webcam could be obtained, including using a library that wraps OpenCV for Java or using pure JavaScript. The simple way to take a photo and use it in a message will be to just grab it from the user right then and there to send within the message. getUserMedia() seems like it should do the trick, if not then the java library [sarxos/webcam-capture](https://github.com/sarxos/webcam-capture) also seems promising.
