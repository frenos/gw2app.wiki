# Introduction
In this Tutorial we will start with a fresh linux machine and show all the steps to get a development enviroment up and running for gw2app.

## Common system installation
First we need python and several other packets available on the system.

`apt-get install python python-dev python-virtualenv git`

If you are not on a debian-based distro use your systems own package-manager.

## Setting up the Enviroment
First create a/switch to the folder you want to run gw2app from.

`mdkir gw2app-dev`

Now clone the repository:

`git clone https://github.com/frenos/gw2app.git`

Then switch in the new directory and create the virtual enviroment:

`cd gw2app`

`virtualenv gw2appenv`

Then use the created venv to install the dependencies for gw2app:

`./gw2appenv/bin/pip install -r requirements.txt`

If you plan on using a mysql database also install mysql-python:

`./gw2appenv/bin/pip install mysql-python`

## Configure and run the App
copy config.sample.py to config.py and edit it with your settings.



