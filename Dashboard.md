This dashboard was created to make the script management easier for the user, instead of the old and "not so friendly" script GUI from **Streamlabs Chatbot**

## Opening the dashboard:

The dashboard can be opened in two different ways:

### Using command lines

> [!note]
>
> For simplification purposes, from this point we'll assume that **Streamlabs Chatbot** is installed inside the the folder **C:\SLCB**. If you have a different default downloads folder or saved the files in a different folder, replace `C:\SLCB` by the folder containing the correct path where the chatbot application was installed and when readong this document.

To open the dashboard using your favorte shell (terminal) and type the commands below when it opens, if you have just one version of Python (Python 2.7.13) installed on your machine - remember to press enter after typing each command:

```powershell
# If a single version of python is installed
$ pip list
$ cd C:\SLCB\Services\Scripts\SLCB_SendSounds\SendSounds-GUI
$ python SendSounds_App.py

# If multiple versions of python are installed
$ cd C:\SLCB\Services\Scripts\SLCB_SendSounds\SendSounds-GUI
$ py -2 SendSounds_App.py
```

> [!tip]
>
> If you are using Powershell as the terminal, both commands can be entered in a single line, just like the example below, for example. I this guide we'll keep posting the commands line by like to prevent any confusion. It's also possible to press the `Tab` key on your keyboard to have access to the auto-completion for folder names / files on in some terminals, making it easy to not mistype any folders names / file locations.

```powershell
  $ cd C:\SLCB\Services\Scripts\SLCB_SendSounds\SendSounds-GUI; python SendSounds_App.py
```

> [!important]
>
> Always execute the commands listed here as an adminitrator. This means that when opening your terminal, remember to ensure that this is opened as admin of your computer

### Using Streamlabs Chatbot

Opening the dashboard using Streamlabs Chatbot is a lot eaiser than using the command lines. But there is a catch to it, this will "lock" the bot execution for as long as the dashboard is opened.

To open the dashboard using Streamlabs Chatbot, you can either:

1. **Click on the button `Open Dashboard` in the Script GUI inside the `Scripts` tab of the chatbot**; or
2. **IF you have already [imported](./Commands/#importing-commands) and enabled the commands provided with the script to your `Commands` tab, just type the command `!soundsdb` on the bot's console tab**.

---

## Dashboard Details:

Whenever the **dashboard** is opened, no matter the way you chose to do so, a black window with some log actions will be displayed on screen. By any means close that window or the **dashboard** will be closed with it.

When you open the dashboard for the first time, some default/basic settings are created for use with the script.

The dashboard is formed by sections, as described below:

### General:

This tab is used to control general aspects of the script.

#### Script Settings:

![Script Settings](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/script-settings.png)

1. **Sounds/Commands custom trigger**
   - Use this to define which trigger viewers will use to play any sound effect. Anything typed inside this box will be used.

> [!tip]
>
> Avoid using the default command triggers (usually `!` - for the bot - or `/` - for Twitch) in this field, to prevent the script from being overloaded by commands possible triggers what would conflict with the sounds

2. **Sounds folder**
   - Use this to enter the folder path where your sounds are stored. The folder can also be selected by clickin on the button `Select a folder...`
   - It's important to notice that it's possible to make use of the default folder, `C:\SLCB\Services\Scripts\SLCB_SendSounds\SendSounds-Sounds`, by copying your sounds to this folder.
3. **Global sound volume (overlay)**
   - Use this to set the global sound volume which can be used as a master volume to all sounds to be played.
4. **Save logs from Streamlabs Chatbot when running the script?**
   - Use this option to select if you wish to save **Streamlabs Chatbot** script logs.
5. **Restore backup**
   - Use this button to revert any changes made to the settings added. This button will work **ONLY** if a backup of a saved script settings is found inside the script folder structure.
6. **Create backup**
   Use this button to create a backup of the last saved script settings. This button will work **ONLY** if a saved script settings is found inside the script folder structure.
7. **Save settings**
   - Use this button to save any changes made to the fields above. By clicking on this button, the script will:
   - Create the a database with a default trigger based on the name of the audio files added in the sounds folder
   - Check for possible database issues which could affect the script functionalities
   - In case you change the sounds folder after the datatase was created, disable the previous sounds to prevent the script from taking too long to load.<sup>[1](#fn_01)</sup>

#### Individual Sounds Adjustments

![sounds-adjustments](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/sound-adjustments.png)

1. **Change settings for sound:**
   - Use this option to select one of the sounds added to the sounds database and enable the customization of the sound.
   - If a specific sound is not displayed on the list, clicking on the button `Refresh list` will force an updated of the listed sounds
   - IF this still do not work, close both the dashboard and **Streamlabs Chatbot** and restart both applications and the list should be updated.
1. **Sound trigger**
   - Use this option to customize a trigger for the selected sound in case you want to change default trigger created when saving the settings
1. **Chat message sent with sound**
   - Use this option to if you want to add an message to be sent with the sound effect when it's played<sup>[2](#fn_02)</sup>
1. **Send chat as**
   - Use this option to define how the chat message set on the option `Chat message sent with sound` will be sent on chat
     - **Chat**: this will send the message as a normal chat
     - **Announcement (/announce)**: this will send the message as an announcement, making it more visible in chat
     - **Action (/me)**: this will send the message as an action
     - **Announcement+Action (/announce /me)**: this will send the message as an announcement while also displaying it as an action
1. **Select Sound volume**
   - Use this option to adjust an individual sound effect volume if the default volume level is not audible
   - It's possible to preview sounds if you want to preview the sound level selected. This will only be enabled IF the optional dependency [pygame 2.0.3](#installing-pygame-203) is installed
1. **Enable the use of this sound on stream?**
   - Use this option to enable or disable the use of the selected sound on the script
1. **Statistics for selected sound**
   - This is a simple display of how many times a specific sound was used since it's addition to dashboard
1. **Save changes**
   - Use this button to save all the changes made on the fields above
1. **Ignore changes**
   - Use this button to revert all the changes made on the fields above
   - This button will not revert changes if changes are already saved by clicking on `Save changes`

#### Database Manager

![Manager](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/manager.png)

1. **Disable entries / triggers**
   - Use this option to disable sounds which files are not located inside the selected **Sounds folder** from being triggered
2. **Delete entries / triggers**
   - Use this option to delete sounds which files are not located inside the selected **Sounds folder**. This action is irreversible!
3. **Enable disabled sound triggers**
   - Use this button to re-enable previously disabled sounds by clicking the button **Disable entries / triggers**
4. **Delete disabled sounds triggers**
   - Use this option to delete database entries where their trigerring were disabled. This action is irreversible!

> [!note]
>
> The database manager should be used with extreme care. Changes made in this section are non-reversible!

#### Logs Controller

![Logs](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/logs.png)

1. **Open Dashboard Logs Folder**
   - Use this button to open the dashboard logs. A new log is created automatically whenever the dashboard is opened.
1. **Delete Dashboard Logs**
   - Use this button to delete all logs created by the dashboard execution
1. **Open Dashboard Logs Folder**
   - Use this button to open the script logs. A new log is created automatically whenever the **Streamlabs Chatbot** is opened, if the option `Save logs from Streamlabs Chatbot when running the script?` is enabled.
1. **Delete Dashboard Logs**
   - Use this button to delete all logs created by the **Streamlabs Chatbot** execution
1. **Delete All log files**
   - Use this button to delete all logs created by the both dashboard and script execution

> [!note]
>
> Remember that logs are important for the developer to track down any issues in case you need support. Deleting them may optmise disk space, but also make issues thracking hard.

### About

This tab is used to display some basic and aditional information about the script.

---

###### <a name='fn_01'>1</a>: Keep in mind that the script loading is still affected by how many sounds are stored in the sounds folder

###### <a name='fn_02'>2</a>: Note that it's also possible to add any chat message using custom commands. To learn more, please refer the section [Creating Custom Commands](./Creating-custom-commands).

