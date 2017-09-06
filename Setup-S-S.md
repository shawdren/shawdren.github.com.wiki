Setup SS for ubuntu

`apt-get update`
`apt-get install python-pip`
`pip install shadowsocks`

create a new config file for it
> etc/shadowsocks.json

`{`
    `"server":"my_server_ip",`
    `"server_port":8388,`
    `"local_address": "127.0.0.1",`
    `"local_port":1080,`
    `"password":"mypassword",`
    `"timeout":300,`
    `"method":"aes-256-cfb",`
    `"fast_open": false`
`}`

server, server_port, password need changed by yourself.
then run this cmd to start service.

` ssserver -c /etc/shadowsocks.json -d start`

To add this cmd to below file in order to auto start when restart server.
/etc/rc.d/rc.local

android client:　http://shadowsocks.en.uptodown.com/android/download