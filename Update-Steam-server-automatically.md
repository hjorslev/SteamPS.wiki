# Update Steam server automatically

## Introduction

This guide will show a way of updating of a Steam based server automatically by
also taking into consideration if the server is populated or not.

**NB!** This script does not take backup into consideration, so please have your
own solution at hand in terms of backing up configurations etc. so you easily
can revert, if needed.

## Requirements
0. Game server ...
1. PowerShell module [SteamPS](https://www.powershellgallery.com/packages/SteamPS/)
2. Server is added to [Rust Servers Info](https://rust-servers.info)
3. Game server running as a Windows service
4. Optional: Discord [webhook](https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks) for a channel

### 1. Install SteamPS

First, we need to install the SteamPS.

1. Run the following from an elevated prompt:

```powershell
Install-Module -Name SteamPS
```

When SteamPS is installed we will need to use the cmdlet from the module to install
SteamCMD.

2. This is done by calling Install-SteamCMD from an elevated prompt:

```powershell
Install-SteamCMD
```

Optional: By using the parameter -InstallPath you can specify a custom install location
of SteamCMD.

### 2. Add server at Rust Servers Info (RSI)

We will need to add our server to [Rust Servers Info](https://rust-servers.info) which will track information about our server giving us information such as the total number of online players.

1. [Add server](https://rust-servers.info/add.html)
2. When the server is added you will find the servers ID in the URL e.g.:
[https://api.rust-servers.info/info/2743](https://api.rust-servers.info/info/2743)
-- you will need this ID later.

### 3. Game server running as a Windows service

You will need to have your game server running as a Windows service. I use FireDaemon Pro to do this, but you can also find free alternatives such as [How to Run Any Program as a Background Service in Windows](https://www.howtogeek.com/50786/using-srvstart-to-run-any-application-as-a-windows-service/) or [Run as Service](http://runasservice.com/).

### 4. Send a message to Discord when script is executed

I have set the script to run every night. In order to keep track of what happens, without logging on to the server, I use the module [PSDiscord](https://github.com/EvotecIT/PSDiscord) to send messages to a Discord channel.

You will need to [create a webhook](https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks)
in the Discord channel you want notifications sent to. Have the webhook URL in mind.

## Updating the server

This example is aimed at the game [Ground Branch](https://www.groundbranch.com/), but will probably work for any
game server that can be updated through SteamCMD and uses [Steamworks](https://partner.steamgames.com/).

In the below examples there are four parameters: AppID, ServiceName, RSIServerID and DiscordWebhookUri.

*AppID* is the Steam Application ID - you can find it at [steamdb.info](https://steamdb.info/) or by using the cmdlet [Find-SteamAppID](https://hjorslev.github.io/SteamPS/Find-SteamAppID.html).

*ServiceName* is the Windows Service Name. You will define it yourself when creating the Windows Service.

*RSIServerID* is the ID of your server when you add it to Rust Servers Info.

*DiscordWebhookUri* is created when you create a webhook for the Discord channel.

```powershell
Update-SteamServer -AppID 476400 -ServiceName 'GB-PG10' -RSIServerID 2743 -DiscordWebhookUri 'https://discordapp.com/api/webhooks/....'
```
