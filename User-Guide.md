

## Using the Script:

To use the script after everything is customized as you want, all that needs to be done is to make use of the trigger to play an added sound in the dashboard.

As an example, if your command trigger was set to `#` and you have an sound effect with the trigger `my-sound`, the sound commands are triggered by any viewer using `#my-sound`.

<hr>

## Creating Custom Commands:

The way this script was written, makes it possible for you to create custom scripts possible of doing anything allowed by **Streamlabs Chatbot**.

To create a custom command compatible with the script, follow the steps below:

1. Open the **Streamlabs Chatbot Commands** tab

![Commands](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/commands.png)

2. Click on the button `Add`

![Add](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/add.png)

3. Add the command as any other, but remember that inside the field `Command` (displayed in the image below), the value entered **MUST** begin with the selected trigger defined on `Sounds/Commands custom trigger` and then the name of the trigger saved on the database

a. Blank command

![Basic](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/basic.png)

b. Filled info assuming the selected triger is `#` and the sound trigger is `my-sound`

![Basic Filled](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/basic-filled.png)

4. Proceed with the command creation following the **Streamlabs Chatbot** documentation for creating commands

<hr>

## Troubleshoot:

This is a quick information on how to trobleshoot some of the issues found during the execution of the script. If your issue is not listed here or the solution provided does not work for you, [contact the developer](https://rebrand.ly/vonDiscord) so we can try to find a solution for your specific case.

### Dashboard does not open:

The most common cause for the integrated dashboard not to open is mainly because there is more then a single Python install on the user machine or Python 2.7.13 did not created the necessary enviromental variables in order to work properly.

If you think that's the case, be sure to adjust the user and system variables as displayed below, by placing the correct instalation path as displayed on the images (the images assume that **Python 2.7.13** is installed on the root directory of **D:\\** drive and that the aditional version of Python in the current machine is **Python 3.12**).

1. **User Environment Variables Settings**:

![User Environment Variable](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/user-env.png)

1. **System Environment Variables Settings** :

![System Environment Variable](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/system-env.png)

- If you use a different operational system other than Windows, you may need to check the documentation of your operational system in order to set the environmental variables as displayed above.
- If you use Windows, have followed the ins
