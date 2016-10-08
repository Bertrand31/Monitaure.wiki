This page will teach you the basics of Monitaure's alpha version.

# Monitaure's purpose
Monitaure is a web service allowing system administrators to create "checks".
Each "check" is defined by a name (useful only to you, so you can quickly identify which check does what), a domain name or an IP address, and a port number.

Once a "check" is defined, Monitaure will try to connect to the corresponding domain name or IP address, through the specified port, every 5 minutes.
If that connection fails and the notifications are active for this check, you get instantly notified (through multiple ways, wich we will cover later).