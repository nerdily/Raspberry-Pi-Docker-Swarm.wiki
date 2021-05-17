# Intro
I wanted to set up a Docker Swarm to containerize the services I currently run on a single Raspberry Pi 3B+. The single Pi is a point of failure and I wanted some redundancy, particularly for my network controller. (UniFi).

# Services to implement
* [Portainer](http://portainer.io) - Frontend UI for managing the Docker Swarm. I would encourage anyone setting out on containers to first work on the command line so that you understand the fundamentals of what the UI would be doing. There are also benefits of the UI such as a complete overview of the Swarm that some of the commands do not give. (Example: The `docker volume` command only sees volumes on the current node you are logged into, not across the node. Portainer congregates all volumes across the Swarm)  
* [Pihole](https://pi-hole.net) - Network-wide ad blocking. Highly effective and basically an essential with the crap-laden web these days.  
* [Deluge](https://www.deluge-torrent.org) - A way to gather things that fall off the back of internet-based trucks.  
* [Samba](http://samba.org) - Tried and true file sharing. I have the [VLC](https://videolan.org) app on my AppleTV and use it to watch media from the server. Or, same app on the iPad. Works quite well when I'm away from home and I VPN into the network on the iPad.

I have 2 Raspberry Pi 4 (4GB) models configured in a physical stack. Each is connected to gigabit ethernet on a distribution switch hanging off of my main router so the intra-cluster traffic would be localized. Each has a USB attached [4TB spinning disk](https://www.amazon.com/dp/B0713WPGLL/).

### References
When making yaml files for `docker stack` [this](https://docs.docker.com/compose/compose-file/compose-file-v3/) is a critical reference.