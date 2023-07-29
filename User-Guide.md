# [SLCB] SendSounds User's Guide

## Introduction:

### Motivation:

###

## Importing Commands:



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

## Creating commands:
