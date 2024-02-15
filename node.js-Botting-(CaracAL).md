# CaracAL Botting

- Based on [CaracAL](https://github.com/numbereself/caracAL.git)

## Install

- assumes NVM installed ( `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash` )
- CaracAL Repo suggests Node 14, but i'm running `node v21.6.1` and it's working -- `nvm install node 14`

```bash
$ git clone https://github.com/numbereself/caracAL.git
$ cd caracAL
$ npm install

#if you want caracAL to autostart run
#chmod +x ./start_on_boot.sh
#./start_on_boot.sh
# This installs a systemd unit 

# To start 
$ node main.js
```

## Config

1. This will prompt you for email/passwd and login to your account
1. THIS WILL CREATE A config.js FILE FOR YOU TO EDIT
1. You can choose which characters to enable here in a tui interface - select & enable. 
1. Select Deploy and hit enter when ready
1. CTRL+C and end
1. vi config.js
1. Edit the script locations for each character:
1. If you put in the path /scripts/characterName.js
   1. it will default to caracAL/CODE/scripts/characterName.js pathing
1. Set the options you want -- e.g enable_bwi , enable_minimap, and the port for the webUI if you want them on
1. node main.js and start again and your character should login and start processing their scripts.
1. you can still access the characters via /comm interface

# Start Script

```bash
#!/bin/bash
dt=$(date +"%Y_%m_%d_%I_%M_%p");
#echo $dt
node main.js > $dt.log
```

# WebUI Example

![](https://i.imgur.com/H5S0sRO.png)