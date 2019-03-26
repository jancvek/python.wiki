- copy paste (run this on file location)
`sudo cp weather.timer /etc/systemd/system`
- run service or timer
`sudo systemctl start weather.timer`
- see service log file
`journalctl -u weather.service`

***

- run virtual environment on location with venv map `source venv/bin/activate`

***

- run django on location with manage.py `python manage.py runserver 0.0.0.0:8000`
- -||- to run it in background (will exit when we close the terminal!) `python manage.py runserver 0.0.0.0:8000 &`
- -||- to run it in background evan if we close the terminal (we need to have instaled screen app):
 1. `screen`
 2. `python manage.py runserver 0.0.0.0:8000`
 3. Now press `Ctrl+A` and then `press d` to exit from this screen.
 4. This way you can simply go back in and type: `screen -r`