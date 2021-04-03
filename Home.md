# Intro
I wanted to set up a Docker Swarm to containerize the services I currently run on a single Raspberry Pi 3B+. I have 2 Raspberry Pi 4 (4GB) models configured in a physical stack. Each is connected to ethernet.

## Preparation
1. [Download Raspbian Lite](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-32-bit)
2. Flash SD cards with Etcher or other utility
3. Mount card on Mac and do:
`touch /Volumes/boot/ssh` to enabled SSH upon first boot.
4. In /boot/config.txt add the line `arm_64bit=1`. This will ensure the Raspberry Pi 4 uses a 64-bit kernel.
5. Boot the Pis. 
6. Use network controller to find IPs and assign the same IP via DHCP reservation.

## OS Setup

7. [Setup certificate-based SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)
8. Update each Pi with `sudo apt-get update && sudo apt-get dist-upgrade`
9. Configure pi with `sudo raspi-config` and set up hostname, localization (time zone, language), and expand file system.
10. Reboot

## Install Docker on each Pi
11. Use the convenience script to install Docker (as of this writing it was the only supported method of getting Docker onto Raspbian. Other distributions support using repos). `curl -fsSL https://get.docker.com -o get-docker.sh`
12. `sudo sh get-docker.sh`
13. `sudo usermod -aG docker (username)`

## Start the Docker Swarm. On the Docker Manager:
14. `docker swarm init`

## Join Docker Workers to the Swarm. On each Worker node:
15. `swarm join --token (token) (manager):2377` This command should be generated from the Docker Manager

## Docker Status
16. `docker node ls`

```
ID                            HOSTNAME         STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
jyhbh7ftvquajdyf8goqjrd76 *   dock-master-01   Ready     Active         Leader           20.10.5
md5jkf5dzilrfeimgj4c1jwsb     dock-worker-01   Ready     Active                          20.10.5
