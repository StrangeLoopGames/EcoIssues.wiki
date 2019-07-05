
While Linux is not officially supported, issues should be reported

## Installing

(Experimental) To install required packages, run ./install.sh in the server directory (v0.8.3.0+)

(Experimental) To run the server, run ./EcoServer.sh or ./EcoServer32.sh (v0.8.3.0+)


Reported working configurations:

| OS Version                         | Packages                                       | Status  |
| ---------------------------------- | ---------------------------------------------- |-------- |
| Ubuntu 18.04.2 LTS (Bionic Beaver) | mono-complete 4.6.2.7 (default)                | Working |
| Docker (mono:5.14)                 | mono-runtime 5.14.0.177<br> mono-devel 5.14.0.177<br> ca-certificates-mono 5.14.0.177 | Working |

## Docker
You can download a docker image of the server using the command:
`docker pull strangeloopgames/eco-game-server`

See https://hub.docker.com/r/strangeloopgames/eco-game-server for more details.