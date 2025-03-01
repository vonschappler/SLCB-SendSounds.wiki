## About the dashboard:

<hr>

## OBS Settings:

This set of instruction is going to help you on adding and setting **OBS** to use the script.

### Adding the Overlay

Adding the overlay to use with this script works as adding any overlay on it. But in order to provide a better set of instructions to maximize the compatiblity between the script and **OBS**.

**NOTE: Remember that the order how the applications _Streamlabs Chatbot_ and _OBS_ are opened may affect in the final result. _ALWAYS_ open the chatbot before opening OBS!**

1. Right-click on the script name `[SLCB] SendSounds` on the **Scripts** tab on **Streamlabs Chatbot** and select the option `Insert Api Key`
2. Select the scene where you want to add the overlay
3. Add a new Browser Source on **OBS** on the selected scene with the name you want

![New scene](./images/new-scene.png)

4. On the source properties, make sure that:

   1. The option `Local file` is unchecked
   1. The option URL has a value that matches the format:

      `file:///<script_folder>/SLCB_SendSounds/SendSounds-Overlay/sendsounds.html`

      replacing `<script_folder>` by the directory where your script is installed

   1. Both `Width` and `Height` are set to `1`
   1. The option `Control audio via OBS` is chekced
   1. The option `Refresh browser scene when scene becomes active` is checked
   1. Everything else is set as default

![OBS settings](./images/properties.png)

5. Set the volume level of the source created to the maximum value (0db)

![Volume level](./images/volume.png)

6. Adjust the tracks settings in a way it would play on both stream and VODs inside OBS, making sure to organize your audio tracks on the settings. An example of those settings is displayed below.

![Settings A](./images/obs-settings_a.png)

![Settings B](./images/obs-settings_b.png)

<hr>

## Using the Script:

To use the script after everything is customized as you want, all that needs to be done is to make use of the trigger to play an added sound in the dashboard.

As an example, if your command trigger was set to `#` and you have an sound effect with the trigger `my-sound`, the sound commands are triggered by any viewer using `#my-sound`.

<hr>

## Creating Custom Commands:

The way this script was written, makes it possible for you to create custom scripts possible of doing anything allowed by **Streamlabs Chatbot**.

To create a custom command compatible with the script, follow the steps below:

1. Open the **Streamlabs Chatbot Commands** tab

![Commands](./images/commands.png)

2. Click on the button `Add`

![Add](./images/add.png)

3. Add the command as any other, but remember that inside the field `Command` (displayed in the image below), the value entered **MUST** begin with the selected trigger defined on `Sounds/Commands custom trigger` and then the name of the trigger saved on the database

a. Blank command

![Basic](./images/basic.png)

b. Filled info assuming the selected triger is `#` and the sound trigger is `my-sound`

![Basic Filled](./images/basic-filled.png)

4. Proceed with the command creation following the **Streamlabs Chatbot** documentation for creating commands

<hr>

## Troubleshoot:

This is a quick information on how to trobleshoot some of the issues found during the execution of the script. If your issue is not listed here or the solution provided does not work for you, [contact the developer](https://rebrand.ly/vonDiscord) so we can try to find a solution for your specific case.

### Dashboard does not open:

The most common cause for the integrated dashboard not to open is mainly because there is more then a single Python install on the user machine or Python 2.7.13 did not created the necessary enviromental variables in order to work properly.

If you think that's the case, be sure to adjust the user and system variables as displayed below, by placing the correct instalation path as displayed on the images (the images assume that **Python 2.7.13** is installed on the root directory of **D:\\** drive and that the aditional version of Python in the current machine is **Python 3.12**).

1. **User Environment Variables Settings**:

![User Environment Variable](./images/user-env.png)

1. **System Environment Variables Settings** :

![System Environment Variable](./images/system-env.png)

- If you use a different operational system other than Windows, you may need to check the documentation of your operational system in order to set the environmental variables as displayed above.
- If you use Windows, have followed the ins
