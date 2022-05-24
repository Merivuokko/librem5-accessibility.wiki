Librem 5 can be used as a phone from the command line, but admittedly it will be too complex for any real use.
However, you can try and use mmcli to place calls.

Here is an example:
```sh
librem5$ mmcli --list-modems
# Note the modem number in the output

librem5$ mmcli --modem \<MODEM NUMBER\> --voice-create-call=number=\<PHONE NUMBER\>
```

To answer a phone call, do:
```sh
librem5$ mmcli --modem \<MODEM NUMBER\> --voice-list-calls
# Note the call id.

librem5$ mmcli --modem \<MODEM NUMBER\> --accept -o \<CALL ID\>
```

SMS is doable in a similar way.
