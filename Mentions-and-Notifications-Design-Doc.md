# Design Doc: Mentions and Notifications
Status: Draft  
Author: Jordan Tyner  
Last Updated: 06.08.2018 

## Objective
The objective of these features is to allow users to communicate more effectively by allowing users to respond to other users by mentioning other users in their messages, and implement a notification system to allow users to effectively be informed when other users are mentioning them in their messages.

## Overview
### Mentions
To mention another user, one will put ‘@‘ and another user’s username anywhere in their message. Any username mentioned in a message will be displayed in bold.  

### Notifications
Users will be notified when they have been replied to or mentioned. There will be a Notifications tab on the nav bar, that will show the number of unread notifications while on any page. The number of notifications, if any, will also be displayed in the title of the webpage (visible in the web browser’s tab bar). Users can click on the link in each notification to be brought to the chat room containing that message, which will also clear the notification. The user can also clear all notifications by clicking the “Clear” button at the bottom of the page.  

![](https://i.imgur.com/v7uVZIZ.png)
A prototype of the notifications tab on the nav bar showing two unread notifications.

![](https://imgur.com/kYjrogc.png)
A prototype of the notifications page.
## Detailed Design
### Notification Class
A new class called Notification will keep track of Notifications given to users. The notification class will keep a reference to the relevant message, the user it is notifying, and a Boolean indicating whether or not it has been read.
### Parsing Messages
A new method findMentions in chatServlet will be called on each new message sent. First, it will check if the message string contains a ‘@‘. If it does not, then no one will need to be notified of the message, and the function will return. If it finds a ‘@‘, it will check to see if the immediately following characters are a registered username. If they are, the method will create a notification object with the mentioned user. 
### Checking for Notifications
A new Servlet class called NotificationServlet will allow each page to check for notifications when it is loaded. It will keep an list of all Notification objects, and have a method called findNotifications that when given a user, will find and return a list of any notifications relevant to that user. 
### Clearing Notifications
When notifications are interacted with from the Notifications page, or explicitly cleared, the Notification object(s) will be deleted and removed from the list of notifications.
## Caveats
One issue to watch out for while implementing these features is to make sure that Notifications work properly for messages that mention multiple users, and that there are no bugs in weird circumstances such as messages that end in “@“ but have no characters following it.

