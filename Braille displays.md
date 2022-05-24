PureOS has BRLTTY packages in its repository, which makes it very simple to get bRLTTY up and running.

```sh
librem5# apt-get install brltty brltty-speechd brltty-x11 espeak-ng
```

It may be particularly practical to store your BRLTTY configuration to a separate file, like /etc/brltty.conf.my. To include this file from /etc/brltty.conf, run:
```sh
librem5# sed -i '1s|^|include /etc/brltty.conf.my\n\n|' /etc/brltty.conf
```

To connect to a display with bluetooth, run:
```sh
librem5# bluetoothctl
```
