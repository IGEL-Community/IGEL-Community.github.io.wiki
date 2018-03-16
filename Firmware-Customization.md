**switch to external Analog or external Display Port**

> System -> Firmware Customization->Custom Commands->Desktop Commands->Final Desktop Command

external analog device:

`su user -c "pacmd set-card-profile 0 output:analog-stereo"`

external Display-Port:

* UD3-LX50:

```
su -c "pacmd set-card-profile 0 output:hdmi-stereo" user
su -c "pacmd set-card-profile 1 off" user
```
* UD5-LX30 (sound preferences do not show the displayport audio device):

`su -c "pacmd set-card-profile 0 output:hdmi-stereo" user`

* UD5-LX40:

`su -c "pacmd set-card-profile 0 output:hdmi-stereo" user`

* UD6-LX51:

`su -c "pacmd set-card-profile 0 output:hdmi-stereo-extra1" user`

Please reboot the client afterwards so that the settings can take effect at boot time