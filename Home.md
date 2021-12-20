# SuperChat

This is our final project for Mobile Dev. This chat app, created by Karen, Adler, and Andrew, has a simple and intuitive user experience that allows you to talk to your friends, save their contact information, set a friend as a 'best friend', view and send files in a nice way, and more. We support direct messages and group chats!

We implemented API from [getstream.io](https://getstream.io/chat/) to handle many of the chat features themselves, and we have multiple custom modules that add to this implementation.

It can be noted that this is somewhat incomplete. We didn't have a server, so we were unable to fully implement a synced user base and other server-side features such as authentication and channel administration. We simulated authentication and user account storage client-side using Android [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences). The main drawback to this is user accounts are volatile to changes in name and password, because we aren't able to query the users from the API for authentication. This would be very easy to implement if we had an application server running, and so this would be the next steps for developing SuperChat.

## Running SuperChat

Currently, this is just an Android Studio project. If you want to run it, you may clone the master branch to your machine, and open the folder created within Android Studio. At that point, you can build the application and run it on an AVD or your own device. 

## Signing Up

You will not be able to use this application until you create an account. From the login screen, there is clickable text that brings you to the signup page. You can add the required information and submit, in which case your account will be stored (for now, locally on your phone). Once you're signed up, it will bring you back to the login screen and you can log in using the account you created.

When you sign up, the application opens up a connection to the API, and creates (and for now, it can update) a User with your information. You may have as many accounts as you'd like to be stored on the phone.  

## Logging In

Once you've signed up, you can type in the credentials you just created, and it will log you in. If you've already logged into the app, it will save that state and log you in on the next time you start the application. You may swap accounts by logging out, and logging back into another.

## Navigation

Once logged in, you have access to a navigation menu by clicking the fancy burger icon on the top-left of the screen. You have a few options that you can choose.

### My Friends
Clicking this option will bring you to a list of your friends, which you can then add to channels and chat with.

### Add Friends
This option will bring up a screen in which you can add new friends.

### Conversations
This option brings you to the Conversations screen, which lists the channels you are a member of.

### Logout
This option will log you out of the application and bring you back to the login page.


## Conversations

This is the list of chats for a given user. It will list all of the channels that you're in, and you can click one to view the actual conversation. We also support viewing chat information and channel deletion. To perform this, swipe left on a channel item, which shows those options. This takes place inside the "Chat" activity.

### Deleting a Channel
Deleting a channel will also delete the channel for any other user in the channel. This is only doable by someone with admin privileges, and users for now are simulated with this role.  

### Channel Info
Clicking on the information icon will of course show some information about the channel. This includes the channel name, the people in the channel, and it gives the option to leave the channel, or go back to the channel list. You may leave a channel if is a group chat, but you cannot leave a channel if it is only you and someone else.

### Creating a Channel
Clicking the 'plus' icon on the bottom right of the screen will allow you to create a new channel with a custom name, and you can then add people to that channel afterwards. 

### Adding someone to a channel
Holding down on a channel item will bring up a prompt to add a user to the given channel. You type in your friend's email, and it will add them to the channel if they're registered!

## Chat Screen

This is the actual chat window. It will show the chat that was clicked on in the channel list. The chat has a lot of functionality! We support things like replies (in main chat thread and in new thread), mentions, message editing, and reactions! Along with that, we have attachment support and you are able to save those files to your device. The files will stay inside the chat for 2 weeks otherwise, and will expire after that. This takes place in the "ChannelActivity" activity.

### Adding someone to the chat/channel
You may also click the 'invite' button on this screen to add someone to the current chat. You type in your friend's email, and it will add them if they're registered!

## Friends

Friends were something difficult to fully implement due to the way we had our app set up. Currently, we simulate friend requests, and store the friends linked with a given user on the local client. The friends list was unfortunately a lot more than expected because of this. We have an example page coded up in the app that shows what it would look like when fully implemented, and this would be something we'd take care of next after handling authentication and user storage on an application server. 

## Files

We allow files to be sent and received, and the user can save those files onto their device. The files will stay in the chat server for two weeks before expiring, so if the user wants to save them before that, they can. We originally planned on the display for these files being more fleshed out, but due to time constraints and some code blockers, we didn't have it fully implemented. Android is thankfully powerful enough that it can assist in handling these, though, and it will suit most users' needs. 