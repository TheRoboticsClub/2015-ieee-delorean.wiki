`nc -l -u -p 8086 <ip> | mplayer - -fps 20 -cache 1024`

`raspivid -n -w 854 -h 480 -fps 20 -t 9999999 -o - | \
> nc -u <ip> 8086`

This starts raspivid and netcat streaming by udp. Also, we must try if we can use vbr.

raspivid -qp <value> -b 0