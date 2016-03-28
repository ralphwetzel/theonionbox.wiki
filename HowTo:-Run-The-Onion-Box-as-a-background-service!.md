## HowTo: Run The Onion Box as a background service

This tutorial explains the steps necessary to launch **The Onion Box** as a background service on **init** based Linux systems. This is a feature supported by The Onion Box as of [Release v2.1](https://github.com/ralphwetzel/theonionbox/releases/tag/v2.1).

I have to tell 'Thank You' to [SC. Phillips](http://www.scphillips.com) whose [Blog](http://blog.scphillips.com/posts/2013/07/getting-a-python-script-to-run-in-the-background-as-a-service-on-boot/) gave a perfect starting point for this endeavour!

Let's assume, you've stored your OnionBox files in a directory called `/home/pi/theonionbox`. Your intension is to run The Box as user `pi` (which is by far better then operating it as `root`!).

* Change to the directory where you stored the OnionBox files: `cd /home/pi/theonionbox`
* Ensure that `theonionbox.py` is executable: `sudo chmod 755 ./theonionbox.py`
* Change to the `init.d` directory within `/home/pi/theonionbox`: `cd init.d`
* Within this directory you'll find the init script [`theonionbox.sh`](https://github.com/ralphwetzel/theonionbox/blob/master/init.d/theonionbox.sh) prepared to launch your OnionBox as a background service.
* Ensure that you set the path to the OnionBox files and the user to run the service as intended. Therefore open the file with an editor (here we use _nano_): `nano theonionbox.sh`
* According to our assumptions above, set line 19 to `DIR=/home/pi/theonionbox`.
* Additionally set line 28 to `DAEMON_USER=pi`.
* Close _nano_ and save the changes to `theonionbox.sh`. (Press _Strg+X_ then follow the instructions given!)
* Copy the altered init script to `/etc/init.d`: `sudo cp ./theonionbox.sh /etc/init.d`
* Change to `/etc/init.d`: `cd /etc/init.d`
* Make sure the script you've copied before to `/etc/init.d` is executable: `sudo chmod 755 ./theonionbox.sh`
* Register this service to the system: `sudo system daemon-reload`
* Check that everything works so far: Launch your Onion Box for the first time as a service `sudo ./theonionbox.sh start`. This should give you no error messages but feedback a nice [OK].
* Check that your Onion Box is active: `sudo ./theonionbox.sh status` should tell you `active (running)`.
* Finally run `sudo update-rc.d theonionbox.sh defaults` to link `theonionbox.sh` into init's default launch sequence.

### Remark 1: Log Files
Log files are per default stored into `<theonionbox-root-path>/log/theonionbox.log` and rotated regularly. If you create the directory `/var/log/theonionbox` and set the propper access rights for the user running `theonionbox.py`, the log files will be written there. 

### Remark 2: Linux Systems not using init
If someone managed to run The Box as a service using _Upstart_ or _systemd_, just tell me the procedure and I'll add the details here!

### Remark 3: The Onion Box as background service on Non-Linux systems
Sorry, but running The Onion Box as background service on Non-Linux (e.g. Windows) systems is currently not supported.