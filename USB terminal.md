When you attach a running Librem 5 phone to a Linux host using an USB-C cable, an USB serial tty should be created on the host.
See output of `dmesg` to find the device name.
It should be something like /de/ttyACM0.

Use a serial terminal program to connect to Librem 5.
I used picocom, which works quite well.
I had some terminal configuration issues though, but I did not bother to fix them.
If you run interactive applications, like text editors on Librem 5, your display might be garbled.

```sh
$ picocom /dev/ttyACM0
```

To log in to Librem 5, use the user name `purism` and password `123456`.

**NOTE!** You can change the password with `passwd`, but if you set it to anything else but plain decimal digits, it will be impossible to log in to the graphical shell.

## Rooting Librem 5

I don't think this could be simpler:

```sh
$ sudo -s
```

So no rooting required.
