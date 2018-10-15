Python Service for getting local temperature from rss

TODO:
1. check and update python version. 
1. find source to get temperature
2. create python method to get external temperature from rss
3. create service with reference on python method (https://www.raspberrypi.org/documentation/linux/usage/systemd.md)
[NOTES] there are more ways to run code periodicaly. On the newer versions of linux we can use systemctl comand (default installed) or crone. We are using systemctl.
4. set service to automatically run on reboot and run every N minute - systemctl timer (https://unix.stackexchange.com/questions/198444/run-script-every-30-min-with-systemd and https://www.certdepot.net/rhel7-use-systemd-timers/)
5. see prints of service using journalctl (https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs)
6. access django db from phyton method (service) (https://stackoverflow.com/questions/31785593/how-to-access-django-database-from-another-application)