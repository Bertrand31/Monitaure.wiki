This page will teach you the basics of Monitaure's alpha version.

# Monitaure's purpose
Monitaure is a web service allowing system administrators to create "checks".
Each "check" is defined by a name, a domain name or an IP address, and a port number.

Once a "check" is defined, Monitaure will try to connect to the corresponding domain name or IP address, through the specified port, every 5 minutes.
If that connection fails and the notifications are active for this check, you get instantly notified (more on this later).

An history of each check is kept, allowing Monitaure to generate two types of statistics:

## Global statistics

![Global statistics](https://monitaure.io/images/tmp/global.png)

## Check-specific statistics

![Check-specific stats](https://monitaure.io/images/tmp/specific.png)

# Getting started

First, you have to signup [here](https://monitaure.io/signup). You will receive a welcome email, containing a link to activate your account. Once this is done, you can [log into](https://monitaure.io/login) the app and meet Monitaure alpha version dashboard. Of course, it is empty (for now).

# Creating your first check

To create your first check, click the "Add a check" button.
In the table line that just appeared, fill the fields like so:

1. Name: The name of your check. It isuseful only to you, so you can quickly identify which check does what ;
2. Domain Name or IP: The domain name or IP address of the server you want to monitor. Do NOT enter an URL, or you won't be able to save the check ;
3. Port: The port of the service you want to monitor ;
4. Alerts: Use this slider to activate the notifications. More on this later.

When you're done, click the "OK" button to save the check.

![Creating a check](https://monitaure.io/images/tmp/check.png)

You now have to wait for this check to start getting populated with data.

Once your check is populated, the "waiting" pictogram is replaced with an "OK" pictogram.
You can notice that the global statistics are now populated, and you can click on the newly created check's line to open its detailed statistics.

You can now add more checks to monitor all your servers.

# Installing the app on your phone

Since Monitaure is a progressive web app, it is able to work offline or in poor network conditions.

You can also install it on your phone. After two visits, your browser will prompt you like so:

![Install the app](https://monitaure.io/images/tmp/app-sw.png)

After accepting to install the application, you should notice a new icon on your homescreen.

You can now start the app, even when you're offline or on a bad network:

![Application](https://monitaure.io/images/tmp/app-android2.png)
![Application](https://monitaure.io/images/tmp/app-android.png)

# Receiving notifications

If, in Monitaure's dashboard, you chose to receive notifications for when one of your services goes down, you will receive push notifications and emails from Monitaure.

For emails, no configuration is needed.

For push notifications, if you installed the app on you phone, you automatically opted in:

![Push notifications](https://monitaure.io/images/tmp/push-android.png)

For you desktop browser, if it is Chrome or Firefox, you will need to allow Monitaure to send you notifications.
Then, you will be able to receive notifications like so:

![Push notifications](https://monitaure.io/images/tmp/push-chrome.png)
![Push notifications](https://monitaure.io/images/tmp/push-firefox.png)