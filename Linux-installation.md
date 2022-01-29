## Windows 
- download and install java [here](https://adoptopenjdk.net/) 

**Note**: _Java v11 or newer is required to run the Lavalink.jar. Java v13 is recommended._ If you are using **sdkman** then _its a manager, not Java, you have to install sdkman and use sdkman to install Java_

**Warning**: Java v14 has issues with Lavalink.

- download or gitclone 
```cmd
git clone https://github.com/brblacky/lavalink-server.git
```

- go into the folder with `lavalink-server`

- edit `application.yml` Password and port 

- run for: double click on `start.sh`

**pm2**

- install node.js 
- install pm2 `npm i pm2`
- run `pm2 start java -- -jar Lavalink.jar`
