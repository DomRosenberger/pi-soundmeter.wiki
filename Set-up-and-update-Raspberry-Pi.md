# Set up and update Raspberry Pi

If you already have a running Raspberry Pi, you can skip the section and go to [update your Raspberry Pi](https://github.com/DomRosenberger/pi-soundmeter/wiki/Set-up-and-update-Raspberry-Pi#update-your-rasbperry-pi).

If you have a completely new Raspberry Pi, you will need to install Raspberry Pi OS. The easiest way is to use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) that allows you to install various different images. The default “Raspberry Pi OS (32-bit) will be just fine for our purposes.

![raspberry_pi_default_os](https://user-images.githubusercontent.com/1160957/219878835-6c92c08c-a97e-4541-8440-3d32b53ba5cc.png)

I would also recommend you set up some advanced options like ssh access via user/password and wifi settings. This will allow you to access the Pi directly after flashing the SD card without having to connect a monitor and keyboard to it.

![raspberry_pi_click_options](https://user-images.githubusercontent.com/1160957/219878875-432291ba-5294-43c2-a96f-6c5970b6abac.png)

Enable SSH, set username and password

![raspberry_pi_advancded_options2](https://user-images.githubusercontent.com/1160957/219878908-672fa55d-a16e-4308-b546-fa4219fe2319.png)

## Update your Raspberry Pi

You can ssh to your pi via your defined username and password.

ssh to your Raspberry Pi
```
>>> ssh pi@ip-address-of-your-raspberry-pi
```

Update your Raspberry Pi

```
>>> sudo apt update && sudo apt upgrade -y
```
