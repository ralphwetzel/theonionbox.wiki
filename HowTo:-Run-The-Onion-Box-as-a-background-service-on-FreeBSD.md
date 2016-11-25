## HowTo: Run The Onion Box as a background service on FreeBSD

**THIS IS CURRENTLY EXPERIMENTAL!!**

This tutorial explains the steps necessary to launch **The Onion Box** as a background service on FreeBSD. This is a feature supported by The Onion Box as of [Release v3.0.5](https://github.com/ralphwetzel/theonionbox/releases/tag/v3.0.5).

Let's assume, you've stored your OnionBox files in a directory called `/usr/home/pi/theonionbox`. Your intension is to run The Box as user `pi` (which is by far better then operating it as `root`!).

* Change to the directory where you stored the OnionBox files: `cd /usr/home/pi/theonionbox`
* Ensure that `theonionbox.py` is executable: `sudo chmod 755 ./theonionbox.py`
* Change to the `FreeBSD` directory within `/usr/home/pi/theonionbox`: `cd FreeBSD`
* Within this directory you'll find the script [`theonionbox.sh`](https://github.com/ralphwetzel/theonionbox/blob/master/FreeBSD/theonionbox.sh) prepared to launch your OnionBox as a background service.
* Ensure that you set the path to the OnionBox files and the user to run the service as intended. Therefore open the file with an editor (here we use _nano_): `nano theonionbox.sh`
* According to our assumptions above, set line 29 to `: ${theonionbox_dir="/usr/home/pi/theonionbox"}`.
* Additionally set line 28 to `: ${theonionbox_user="pi"}`.
* Close _nano_ and save the changes to `theonionbox.sh`. (Press _Strg+X_ then follow the instructions given!)
* Copy the altered init script to `/usr/local/etc/rc.d`: `sudo cp ./theonionbox.sh /usr/local/etc/rc.d/theonionbox`
* Change to `/usr/local/etc/rc.d`: `cd /usr/local/etc/rc.d`
* Make sure the script you've copied before to `/usr/local/etc/rc.d` is executable: `sudo chmod 755 ./theonionbox`
* Register this service to the system: `sudo echo 'theonionbox_enable="YES"' >>/etc/rc.conf`
* Check that everything works so far: Launch your Onion Box for the first time as a service `sudo service theonionbox start`. This should give you no error messages.
* Check that your Onion Box is active: `sudo service theonionbox status` should tell you `theonionbox is running as pid xxx.` ... yet might complain about a `$command_interpreter` mismatch - which isn't polite but doesn't hurt.
* That's it!

### Remark 1: Log Files
Log files are per default stored into `<theonionbox-root-path>/log/theonionbox.log` and rotated regularly. If you create the directory `/var/log/theonionbox` and set the propper access rights for the user running `theonionbox.py`, the log files will be written there.

### Remark 2: Troubleshooting
* Please ensure that `/usr/sbin/daemon` is a valid path. If not either edit `/usr/local/etc/rc.d/theonionbox` line 49 or create a symbolic link to your installation's path to `daemon` as `/usr/sbin/daemon`.
* `/usr/local/bin/python` should be defined as well being a symbolic link to the python version you intend to operate with.