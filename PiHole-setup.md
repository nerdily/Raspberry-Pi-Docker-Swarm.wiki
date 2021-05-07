

### Persistent storage locations:
/etc-pihole
/etc-dnsmasq.d

### Run the docker container
`sudo docker run -d --name pihole -p 53:53/tcp -p 53:53/udp -p 67:67 -p 80:80 -p 443:443 -e TZ="America/New_York"  -v etc-pihole:/etc/pihole/ -v etc-dnsmasq.d:/etc/dnsmasq.d/ --dns=127.0.0.1 --dns=1.1.1.1 --restart=unless-stopped --hostname pi.hole -e VIRTUAL_HOST="pi.hole" -e ServerIP="127.0.0.1" pihole/pihole:latest`

### Updating Pihole container to latest
See [here](https://github.com/pi-hole/docker-pi-hole#upgrading-persistence-and-customizations) for more
but basically: 
1. Update latest pihole image: `docker pull pihole/pihole`
2. Stop and destroy current pihole container: `docker rm -f pihole`
3. Restart the container:
`sudo docker run -d --name pihole -p 53:53/tcp -p 53:53/udp -p 67:67 -p 80:80 -p 443:443 -e TZ="America/New_York"  -v etc-pihole:/etc/pihole/ -v etc-dnsmasq.d:/etc/dnsmasq.d/ --dns=127.0.0.1 --dns=1.1.1.1 --restart=unless-stopped --hostname pi.hole -e VIRTUAL_HOST="pi.hole" -e ServerIP="127.0.0.1" pihole/pihole:latest`

