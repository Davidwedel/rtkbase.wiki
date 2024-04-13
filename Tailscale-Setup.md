
# Tailscale Setup

Welcome here! This explains how to use Tailscale with AgOpenGPS and RTKBase.

## Create a Tailscale account

Sign up for a Tailscale account [here](https://tailscale.com/signup)</br>
Create a Tailscale account.

## Install Tailscale on Windows.

Download Tailscale's installer for Windows [here](https://tailscale.com/download/windows/)</br>
Run the installer. Click the new Tailscale icon in your taskbar. If it isn't visible, click the up arrow to show it in the overflow menu.</br>
Click "Log in...". This will open a browser where you can click "Connect", and sign in to Tailscale.</br>
You should be done setting up on Windows. If you have issues check Tailscales website [here](https://tailscale.com/kb/1022/install-windows)

## Install Tailscale on RTKBase server.

SSH into the RTKBase server. Then run: ```curl -fsSL https://tailscale.com/install.sh | sh```</br>
Log in to start using Tailscale by running: ```sudo tailscale up```</br>
Click the link and sign into Tailscale. Click "Connect".

## Disable Key Expiry **Important**

Tailscale has a default key expiry of 90 days. This means that if you don't disable it, you will have to create a new key every 90 days.</br>
Go to the admin page, found [here](https://tailscale.com/admin/) </br>
On each machine, click the 3 dots on the right side and then click "Disable key expiry"</br>

## Set up AgOpenGPS

Set up and turn on the Ntrip Caster page in RTKBase if you haven't already.</br>
In the "Enter Broadcaster URL or IP" field, put "rtkbase.local"(or whatever you might have changed the rtkbase sever name to).</br>
In the Ntrip client page, fill out the username, passowrd, and mount point, to match what you set in RTKBase.</br>

## And that should be it!

Thanks for reading this!
