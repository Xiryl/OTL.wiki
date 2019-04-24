# Requisites
1) You need a VPS or a PC as a server with static IP
   - You can get a VPS on [digitalocean](https://www.digitalocean.com), [vultr](https://www.vultr.com) or other hosting.
   - You can get static ip on [ddns](https://dyndns.it/)

2) Having some skills, I will be short and direct, this is not a guide for noob

# Getting Started

1) install `mqtt phao` on vps and make sure it's working. Assign a port to mqtt broker server.
2) install `ngnix` and set it up
3) install `mongodb` and set it up
4) pull repo
5) config backend `OTL/config/config.json`
6) `npm install`
7) `node OTL/server/server.js`
8) check if API is working

_ok, now you'll be able to use the backend_

9) open `droid-small-controller` w/Android Studio
10) config project `Config.java`

_ok, now you'll be able to use the client_

11) buy a sonoff or a mqtt device
12) if you have a sonoff flash `tasmota` firmware
13) configure mqtt module on sonoff `roomtype$devicetype$devicename$` **IMPORTANT**
14) goto (5) and fix `config.json` you need to insert the above device to whitelist

_ok, now you'll be able to use OTL :)_