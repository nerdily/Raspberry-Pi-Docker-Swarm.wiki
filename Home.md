# Intro
I wanted to set up a Docker Swarm to containerize the services I currently run on a single Raspberry Pi 3B+. I have 2 Raspberry Pi 4 (4GB) models configured in a physical stack. Each is connected to gigabit ethernet on a distribution switch hanging off of my main router so the intra-cluster traffic would be localized. Each has a USB attached [4TB spinning disk](https://www.amazon.com/dp/B0713WPGLL/).

### References
When making yaml files for `docker stack` [this](https://docs.docker.com/compose/compose-file/compose-file-v3/) is a critical reference.