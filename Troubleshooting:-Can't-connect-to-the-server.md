# Can't connect to a local server (started as New Game in-game)

Usually you can't connect to your local server if it was crashed during startup. In this case you have to check server log and if it isn't clear why it fails then, please, create an issue on GitHub with the server log and the client log attached.

You can find more details how to get logs [here](https://github.com/StrangeLoopGames/EcoIssues/wiki/Getting-the-Eco-server-and-client-log-files).

# Can't connect to a remote server

## Router may recognize Eco traffic as DDoS or drop packets for other reasons

Reported in https://github.com/StrangeLoopGames/EcoIssues/issues/15252

### Symptoms

1. You have a router.
2. You disconnected from the server after 5-20 seconds.

### How to check

1. Try to connect directly without the router. If you able to connect without the router then you probably have this issue.
2. If you don't have a router or direct connect doesn't help then probably same thing happens for your provider. Try to contact the provider for troubleshooting.

### Steps to fix

1. Try to manually reboot the router.

## IP address of the server blocked by RosKomNadzor (in Russia).

### Symptoms

1. You can't connect only to specific server(s) with remote IP address (you can ask admin for this info).

### How to check

1. Check https://eais.rkn.gov.ru/ for a server IP address (you can find it in [Player.log](https://github.com/StrangeLoopGames/EcoIssues/wiki/Getting-the-Eco-game-log-file)).
2. Try to connect with VPN.

### Steps to fix

1. You can use VPN.
2. You can ask the admin to move the server to another IP address (or try to solve it with RosKomNadzor).

## Nothing helped

Please create an issue on GitHub with following information:

1. Server connection information (Name/ID/IP:Port)
2. Way how you do connect to it (Continue/Server browser list/Recent/Favorite/Direct connect)
3. Do you have problem with specific server or it happens to every server?
4. Do you know if other users of this server experiences same issue?
5. Attach your [client log file](https://github.com/StrangeLoopGames/EcoIssues/wiki/Getting-the-Eco-game-log-file)
6. Which kind of connection are you using? (LAN, WI-FI, Mobile Internet etc)
7. (Advanced) Do you have external IP and does server has external IP address?