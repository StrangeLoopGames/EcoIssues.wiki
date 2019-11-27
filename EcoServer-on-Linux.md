
While Linux is not officially supported, issues should still be reported and we will get to them when possible.

## Installing

To install required packages, run `./install.sh` in the server directory (v0.8.3.0+)

To run the server, run `./EcoServer.sh` or `./EcoServer32.sh` (v0.8.3.0+)

> Note: Due to a breaking change in Mono 6, it is not supported.

Reported working configurations:

| OS Version                         | Packages                                       | Status  |
| ---------------------------------- | ---------------------------------------------- |-------- |
| Ubuntu 18.04.2 LTS (Bionic Beaver) | mono-complete 4.6.2.7 (default)                | Working |
| Docker (mono:5.14)                 | mono-runtime 5.14.0.177<br> mono-devel 5.14.0.177<br> ca-certificates-mono 5.14.0.177 | Working |
| Linux Mint 19.2                    | 6.4.0.198                                      | Not working |

## Docker
You can download a docker image of the server using the command:
`docker pull strangeloopgames/eco-game-server`

See https://hub.docker.com/r/strangeloopgames/eco-game-server for more details.

## Trouble shooting
* For errors involving the UI, you can run the server with the `-nogui` command line option.
* If running install.sh doesn't work, please create an issue with your OS and details of the run.
* If you get authentication errors
    * Make sure `ca-certificates-mono` is installed
    * Run `cert-sync` as in https://www.mono-project.com/docs/about-mono/releases/3.12.0/#cert-sync
    * For more detail see https://www.mono-project.com/docs/faq/security/
