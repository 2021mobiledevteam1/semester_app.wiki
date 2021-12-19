# SuperChat

This is our final project for Mobile Dev. This chat app, created by Karen, Adler, and Andrew, has a simple and intuitive user experience that allows you to talk to your friends, save their contact information, set a friend as a 'best friend', and view and send files in a nice way. We support direct messages and group chats!

We implemented API from [getstream.io](https://getstream.io/chat/) to handle many of the chat features themselves, and we have multiple custom modules that add to this implementation.

It can be noted that this is somewhat incomplete. We didn't have a server, so we were unable to fully implement a synced user base and other server-side features such as authentication and channel administration. We simulated authentication and user account storage client-side using Android [SharedPreferences](https://developer.android.com/reference/android/content/SharedPreferences). The main drawback to this is user accounts are volatile to changes in name and password, because we aren't able to query the users from the API for authentication. This would be very easy to implement if we had an application server running, and so this would be the next steps for developing SuperChat.

## Running SuperChat

Currently, this is just an Android Studio project. If you want to run it, you may clone the master branch to your machine, and open the folder created within Android Studio. At that point, you can build the application and run it on an AVD or your own device. 

## Signing Up

You will not be able to use this application until you create an account. From the login screen, there is clickable text that brings you to the signup page. You can add the required information and submit, in which case your account will be stored (for now, locally on your phone). Once you're signed up, it will bring you back to the login screen and you can log in using the account you created.

When you sign up, the application opens up a connection to the API, and creates (and for now, it can update) a User with your information.  

## Logging In

