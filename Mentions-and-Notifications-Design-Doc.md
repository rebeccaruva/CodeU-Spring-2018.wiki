# Mentions and Notifications
Author: Jordan Tyner

Last Updated: 07.20.2018

## Objective

These features allow users to communicate more effectively by adding the capability to mention other users in messages, as well as receive notifications when you are mentioned in a message.

## Overview

### Mentions

To mention another user, one will write their username within brackets, **[like this]**. Any username mentioned in a message will be displayed in bold.

![](https://i.imgur.com/yLo6HqP.png)

Two messages each containing a mention.

### Notifications

* Users will receive a Notification when they are mentioned in a message.
* A Notifications tab on the nav bar will show the number of unread notifications a user has.
* Users can click on the link in each notification to be brought to the chat room containing that message.
* Notifications will be separated into Read and Unread groups.
* The user can also clear all notifications by clicking the “Clear All” button at the bottom of the page.

![](https://i.imgur.com/WPNVWbH.png)

A screenshot of the Notifications page showing both a read and unread Notification.

## Detailed Design

### Notification Class

A new class called Notification will keep track of Notifications given to users. The notification class will keep a reference to the relevant message, the user it is notifying, and a Boolean indicating whether or not it has been read.

### Parsing Messages

New code in ChatServlet will use Regex search sent message strings for any text contained within brackets. If that text is a username that can be found in UserStore, then a Notification for that User will be generated.

### Checking for Notifications

A new Servlet class called NotificationServlet will allow each page to check for notifications when it is loaded. It will keep an list of all Notification objects, and have 3 different methods that when given a specific User, will return a List of all of that User’s notifications, or just read or just unread. 

### Clearing Notifications

When notifications are viewed for the first time on the Notifications page, they will marked as read and no longer be shown in the notification count in the nav bar. However, they will still be available for viewing. When notifications are explicitly cleared using the Clear All button, the Notification object(s) will be deleted and removed from the list of notifications.

## Caveats

One issue to watch out for while implementing these features is to make sure that Notifications work properly for messages that mention multiple users, and that there are no bugs in weird circumstances such as messages that end contain left and right brackets with no characters in between them. Also, I need to make sure that mentions function properly in weird circumstances involving multiple brackets, [[like this].




