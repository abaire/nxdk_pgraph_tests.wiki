# Option 1: KD (kernel debugger) protocol 

Use [pykdclient](https://github.com/abaire/pykdclient) ([installable via PyPi](https://pypi.org/project/pykdclient/))

`pykdclient --serve --port 9091 --host 127.0.0.1`

`xemu -device lpc47m157 -serial tcp:127.0.0.1:9091 -dvd_path <path_to_xiso>`

# Option 2: Use xbdm_gdb_bridge

See https://github.com/abaire/xbdm_gdb_bridge
