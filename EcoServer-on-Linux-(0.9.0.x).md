## Installing

The Eco Server is now packaged up so as to not require dotnet or mono to be installed.

### Downloaded from https://play.eco
Install `libc6-dev` and `libgdiplus` packages

This will be provided in a `install.sh` script in a hotfix (0.9.0.2)

> NOTE:Before you can run it, you will need to make the server executable: `sudo chmod +x ./EcoServer`

To run the server, run `./EcoServer`

### From Steam

The server can be found under tools.

When you run it you will be presented with three option:
* Launch: This will just run the server, depending on your shell you may not see anything.
* Launch with Gnome terminal: This will run the server in a new terminal window.
* Install prerequisites (not working until 9.0.2): This will run `install.sh` to install the prerequisite packages.

### From SteamCMD

Install `libc6-dev` and `libgdiplus` packages

To run the server, run `./EcoServer`

## Docker
You can download a docker image of the server using the command:
`docker pull strangeloopgames/eco-game-server`

See https://hub.docker.com/r/strangeloopgames/eco-game-server for more details.