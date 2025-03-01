After doing all the required setup indicated in the previous sections, it's time to really use and test the script.

To use the script after everything is customized as you want and some sounds were added to the script database, all that is required is that required is to call any of the sounds, using the format `<caller><sound_name>`, where called is the trigger .

As an example, if your command trigger was set to `#` and you have an sound effect with the trigger `my-sound`, the sound commands are triggered by any viewer using `#my-sound`.

---

## Creating Custom commands

The way this script was written, makes it possible for you to create your own custom commands capable of triggering the sounds added to this script database to the `faux-audio-channel` provided by the overlay added to `OBS`.

To create a custom command compatible with the script, follow the steps below:

1. Open the **Streamlabs Chatbot Commands** tab

![Commands](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/commands.png)

2. Click on the button `Add`

![Add](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/add.png)

3. Add the command as any other, but remember that inside the field `Command` (displayed in the image below), the value entered **MUST** begin with the selected trigger defined on `Sounds/Commands custom trigger` and then the name of the trigger saved on the database

a. Blank command

![Basic](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/basic.png)

b. Filled info assuming the selected trigger is `#` and the sound trigger is `my-sound`

![Basic Filled](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/basic-filled.png)

4. Proceed with the command creation following the **Streamlabs Chatbot** documentation for creating commands to make this new command available for use by your viewers

> [!tip]
>
> For the matter of orgnization, when adding the new command it's advixed that the command is created within the command group `[SLCB] - SendSounds`, as indicated in the images above.