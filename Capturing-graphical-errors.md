# Prerequisites

## RenderDoc
1. Download RenderDoc from https://renderdoc.org
1. Install RenderDoc, using the "Typical" settings when asked.

## play.eco account (for non-steam issues)
1. If you purchased Eco on steam, you can create and link an SLG account on https://play.eco

# Creating a capture

1. Run RenderDoc
1. Select the `Launch Application` tab
    ![image](https://user-images.githubusercontent.com/431728/192145236-e0dbe9b9-e872-490b-bbf2-8df596985ddd.png)
1. Set the executable to launch, you will only need to run with Steam if you were specifically asked to, or you don't have a https://play.eco account
    1. To run with Steam
        1. Close Steam. Make sure it is closed in the icons on the task bar
            ![image](https://user-images.githubusercontent.com/431728/192146402-f30c1beb-4505-4de9-8da6-299b100eba8d.png)
        1. Click the `...` button to the right of `Executable Path` and select locate steam.exe. It is likely `C:\Program Files (x86)\Steam\steam.exe`
        1. Next to `Command-line Arguments` paste `steam://rungameid/382310`
        1. In the `Capture Options` section, enable `Capture Child Processes`
            ![image](https://user-images.githubusercontent.com/431728/192146803-fdaf5384-c14e-40da-abd3-697b03aba615.png)
        1. Click `Launch`. A new tab will open called `steam`, if the game runs but no tab opens then steam wasn't closed.
        1. Wait for the game to start, then in the `Child Processes` area you should see `Eco.exe`
            ![image](https://user-images.githubusercontent.com/431728/192147003-3f884f3f-8bcf-4e6c-936e-cb4b5a1e52d6.png)
        1. Double click `Eco.Exe` which will open a new `Eco` tab
    1. To run without Steam
        1. Click the `...` button to the right of `Executable Path` and select locate Eco.exe. If you installed the game via Steam, you can locate the path by right clicking on the game in Steam and selecting `Manage` then `Browse local game files`
            ![image](https://user-images.githubusercontent.com/431728/192145436-4a572c70-679b-4049-9de8-5c8d51ddd151.png)
        1. Click `Launch`
1. The game will run and you will see an overlay in the top left corner
    ![image](https://user-images.githubusercontent.com/431728/192145649-46c896b9-3c80-48da-9bec-fcf929d37708.png)
1. Play the game and try to reproduce the issue.
1. Once you have reproduced the issue, press F12
1. Change back to the RenderDoc window, you should now see an capture of the issue in the `Captures collected` area.
1. Right click the capture and select `Save`, and save it somewhere accessible
1. Compress the capture
1. Upload the zipped capture to an online cloud storage like Google Drive or Microsoft OneDrive, and send the link to the developer investigating the issue, or email the link to support@strangeloopgames.com
1. Close RenderDoc, and if you ran with Steam close Steam fully again.

