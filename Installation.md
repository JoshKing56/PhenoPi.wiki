## Dependencies
The following are dependencies for this project:
### Python #TODO: See if I can use python 3.6
* Flask
* picamera
* pyyaml
* wtf-flask
* wtforms

## Setting up the pi
### Enable camera

#### Easy way
The easiest way to set up the camera is to use the raspberry pi configuation utility. On a new installation, the camera should be disabled.

Open the raspberry pi configuration utility:
![raspi-config util](https://projects-static.raspberrypi.org/projects/getting-started-with-picamera/e76b8fa9dd33f22cb9fb38908f3c01348e245447/en/images/raspi-config-menu.png)

Then make sure the camera is set to `Enabled`. Click OK.
![raspi-config util](https://projects-static.raspberrypi.org/projects/getting-started-with-picamera/e76b8fa9dd33f22cb9fb38908f3c01348e245447/en/images/raspi-config.png)


#### The harder way
If the first way didn't work for some reason, you can also try the method below. First, you need to open /boot/config.txt in a text editor (with sudo) and make sure the following lines look like this:

```
start_x=1             # essential
gpu_mem=128           # at least, or maybe more if you wish
disable_camera_led=1  # optional, if you don't want the led to glow
```

## Camera
The camera uses the standard picamera python library