# [SLCB] SendSounds User's Guide

## Introduction:

This script was made with the intention of helping those who wish to separate sound effects audio sent by Streamlabs output to a different channel inside **OBS Studio**. 
### Motivation:

It's well known that Streamlabs Chatbot allows streamers to enable song requests as well as play sound effects using commands on stream. Both audio outputs, though, are sent to the same channel, which can cause one of the possible "complications"

1. Audio overlap between the song request and the sound effects
2. No audio effects being played if the streamer opt-in for not saving a specific track on their VODs to prevent clips and other features from **Twitch** to be played with Copyrighted songs

With this in mind, this script was created per request for the streamer [Gwennsday](https://twitch.tv/gwennsday), so they could still have their sound effects played on clips and VODs while keeping them clear of Copyrighted songs.

#### What the script will do:
  - Simulate a **faux-audio channel** to be added to your track list on **OBS** to separate sound effects added to it from all other audio sent on stream by **Streamlabs Chatbot**
  - Send any sound effect added to it's database, when trigger by a command, to an invisible overlay, which functions as the **faux-audio channel**
#### What the script won't do:
  - Prevent the overlapping audio mentioned
### Features:
  - Bot commands to manage script and database of audio files
  - Better user interface (GUI) made with Python Tkinter to allow easy configuration of the script
  - Auto creation of sound effects commands with just a few clicks
  - Customization of individual sound effects
  - Connection to custom commands created inside the **Commands** tab of **Streamlabs Chatbot**


## Importing Commands:

This script was written  with a set of commands that allow easy control of some features of it.

The commands can be easily imported using the import function in the tabs command.




## Using the Dashboard:

The dashboard can be opened in two different ways:

<details>
<summary>Using command lines</summary>

To open the dashboard using Windows Powershell type the code below when it opens, if you have just one version of Python (Python 2.7.13) installed on your machine:

```powershell
cd <slcb_install>/Services/Scripts/SLCB_SendSounds/SLCB_SendSounds_GUI; python App.py
```

or the command below if you have two or more Python versions installed:

```powershell
cd <slcb_install>/Services/Scripts/SLCB_SendSounds/SLCB_SendSounds_GUI; py -2 App.py
```

**NOTES:**

1. **Remember to replace `<slcb_install>` by the folder path where your Streamlabs Chatbot is installed before running any of those commands.**

2. **If you prever using the normal command prompt, the commands above need to be used in sightly different way (each command on its line, instead of linked with a ';'):**

```cmd
cd <slcb_install>/Services/Scripts/SLCB_SendSounds/SLCB_SendSounds_GUI
python App.py
```
or
```cmd
cd <slcb_install>/Services/Scripts/SLCB_SendSounds/SLCB_SendSounds_GUI
py -2 App.py
```

- **Tip: In order to make this folder typing on the command prompt / Windows PowerShell, make use of the tab key to auto-complete folder names**


3. **Remember to ALWAYS open either Windows PowerShell or the normal command prompt as administrator in order to use the dashboard as an stand-alone application**

</details>

<details>
<summary>Using Streamlabs Chatbot:</summary>

Opening the dashboard using Streamlabs Chatbot is a lot eaiser than using the command lines. But there is a catch to it, this will "lock" the bot execution for as long as the dashboard is opened.

To open the dashboard using Streamlabs Chatbot, you can either:

1. **Click on the button ``Open Dashboard`` in the Script GUI inside the ``Scripts`` tab of the chatbot**; or
2. **IF you have already imported and enabled the commands provided with the script to your ``Commands`` tab, just type the command ``!soundsdb`` on the bot's console tab**.

</details>

## Adding the overlay to OBS

## Using the script:

## Creating custom commands:
