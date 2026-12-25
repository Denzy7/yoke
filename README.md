**NOTE:** The following instructions are for Yoke Classic, a stable version no longer in development, and available in Google Play and F-Droid

If you want a version with customizable layouts, try [**Yoke WebView**](WEBVIEW.md). Yoke WebView is for the moment **only available on GitHub**.

## Yoke Classic (desktop client)

![Accelerometer](media/flightgear.gif)

#### Yoke is a hackable Android gamepad for Linux (and Windows)

Get the Android app on [F-Droid](https://f-droid.org/packages/com.simonramstedt.yoke/), [Google Play](https://play.google.com/store/apps/details?id=com.simonramstedt.yoke) or [Github](https://github.com/rmst/yoke-android).

The client can be installed with
```bash
# Requires Python 3.5+ which comes pre-installed in Ubuntu 16.04 and after.

git clone https://github.com/Denzy7/yoke
cd yoke

# Linux
python3 -m venv venv
./venv/bin/pip install zeroconf python-uinput

#windows 
python -m venv venv
.\venv\Scripts\pip install zeroconf
```
**It's always good practice to use venv instead of raw pip into your system install as it keeps dependencies organized**

On Linux to enable Yoke to create gamepad devices we need to add a udev rule
```bash
yoke-enable-uinput  # you can find that script in the "bin" directory
```
(This can be undone via `yoke-disable-uinput`)

On Windows Yoke needs the vJoy driver. The installer can be downloaded [here](https://sourceforge.net/projects/vjoystick/).

Now you can run the client with 

```bash
# Linux (works from any directory and any shell)
./run-yoke

# Windows
run-yoke.bat
```
The launcher uses the `venv` folder if it exists and passes options through, e.g. `./run-yoke --id 2`.
From the repository folder you can also run the package directly: `./venv/bin/python -m yoke` (Windows: `venv\Scripts\python -m yoke`).
Your computer should then show up in the Yoke app immediately if you are on the same network.

If not check the ip you want to use specifically
```bash
#Linux
ip addr

#Windows
ipconfig
```
and edit [yoke/network.py](yoke/network.py) `def get_ip_address` to return it as a string


### Extras
To test Yoke on Linux you can install, e.g. jstest-gtk:
```bash
sudo apt install jstest-gtk
jstest-gtk  # to run
```

To use Yoke effectively with SDL-based games (e.g. all games using Unreal Engine or Unity3D), you can install the SDL gamepad tool. (If the package is not found, [download the tool from the website](http://generalarcade.com/gamepadtool/).)
```bash
sudo apt install gamepadtool
gamepadtool   # to run
```

### Connecting the phone later
The joystick normally appears when the phone connects and goes away when it disconnects. `--keep-joystick FILE` remembers the last layout in FILE, creates the joystick right away and keeps it when the phone disconnects, so the phone can connect later.

### Multiple virtual devices on the same machine
Each `yoke` process creates one virtual device. To run multiple processes on the same machine make sure to give them different `--id` numbers (any integer greater than 0).

### Security
The communication between the Linux client and the Android app are unencrypted UDP messages. You should therefore use it in networks you trust. However, if you are not in a trusted environment you can always create one via USB or Bluetooth. Just enable USB or Bluetooth tethering on your Android device and connect your Linux computer. This will create a mini-network for just your Phone and Computer and Yoke will work as usual.

### Tweaking
Changing the controller mapping and behaviour of certain axes is very simple. Have a look at `bin/yoke` which is the Python script that is used for the `yoke` command.

If you want to modify more low level stuff that's also pretty easy. The Yoke linux client basically consists of a single Python file `yoke/service.py`.

![Thumbstick](media/thumbstick.gif)

