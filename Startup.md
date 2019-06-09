## Scripts
Currently, there are two scripts that start on boot:
* **onboot.sh**: starts the flask server
* **start_server.sh**: starts browser in kiosk mode

Here is how they are currently run:
* onboot.sh is run from `~/.config/autostart`
* start_server.sh is run from `/etc/xdg/lxsession/LXDE-pi`