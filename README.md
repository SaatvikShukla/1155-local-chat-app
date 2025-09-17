README


Use a mobile hotspot as primary network with mobile data turned off to test without internet connectivity

How to setup 
0. npm install -g qrcode-terminal 
1. nvm use 18 (or newer)
2. npm i
3. node app.js
4. Service is up at localhost:3000. To access on your mobile device check ip below


(How to Identify your local ip endpoint) 
Google: "how to find my local ip address"

Should go something like this 
New Terminal:
$ ifconfig (mac)
$ .....
    .....
    en0: flags=8863<UP,BROADCAST,SMART,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        options=6460<TSO4,TSO6,CHANNEL_IO,PARTIAL_CSUM,ZEROINVERT_CSUM>
        ether 6a:24:09:9f:6f:4a
        inet6 fe80::cd7:e5c6:273e:53a8%en0 prefixlen 64 secured scopeid 0xe 
        inet6 2401:4900:8838:9e0a:4c2:406f:22c3:d5dc prefixlen 64 autoconf secured 
        inet6 2401:4900:8838:9e0a:89c9:1b8b:53ba:598a prefixlen 64 autoconf temporary 
        inet 192.168.1.20 netmask 0xffffff00 broadcast 192.168.1.255
        nd6 options=201<PERFORMNUD,DAD>
        media: autoselect
        status: active
    ...
    ...

or
$ ipconfig (windows)

The inet ip address is your local service endpoint (inet 192.168.1.20 in this demo case)

Once you know your ip address, run
$ qrcode-terminal http://<local ip address>:3000/


-------------


TODO improvements:
1. Integrate Qr-code-terminal plugin to the main run script. 
    Identify local ip, and create qr after running the app.js file without user intervention
2. 