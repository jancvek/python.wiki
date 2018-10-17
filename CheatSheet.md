- copy paste (run this on file location)
`sudo cp weather.timer /etc/systemd/system`
- run service or timer
`sudo systemctl start weather.timer`
- see service log file
`journalctl -u weather.service`