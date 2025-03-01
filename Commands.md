This script was written with a set of commands that allow easy control of some features of it. The commands are inside the script folder in the file `[SLCB] SendSounds_commands.abcomg`, which is the file that needs to be imported to the **Commands** tab inside **Streamlabs Chabot**.

## Importing commands:

The commands can be easily imported using the import function in the tabs command. You can either follow the **Streamlabs Chabot** documentation to learn how to import commands or you can following the steps below.

1. Open the **Streamlabs Chatbot Commands** tab

![commands tab](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/commands.png)

2. Click on the button `Import`

![Import button](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/import.png)

3. Search for the file `[SLCB] SendSounds_commands.abcomg` inside the script folder, selecting it then clicking on the button `Open`

![abcomg file selection](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/abcomg.png)

4. If a pop-up window similar to the one below is shown up, just click on `Yes`

![pop-up](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/pop-up.png)

5. Test the commands and script by typing `!soundsdb` on the bot console. IF everything is working as intended, the script dashboard will open.

---

## Commands details:

The commands are listed in alphabetic order:

1.  **!soundsdb**
    <details>

    **Syntax:** !soundsdb

    **Function:** Opens the dashboard to control the base script settings and sounds database

    **Usage:** Caster

    **Cooldown:** None

    **User colldown:** None
    </details>

1.  **!soundslist**
    <details>
      
    **Syntax:** !soundslist

    **Function:** Lists the last saved sounds from inside the sound database

    **Usage:** Caster

    **Cooldown:** 1 minute

    **User colldown:** 5 minutes
    </details>

1.  **!soundsrld**
    <details>
      
    **Syntax:** !soundsrld

    **Function:** Reloads the script and refresh the database with the last saved information provaded in the dashboard for both base script settings and sounds settings

    **Usage:** Caster

    **Cooldown:** None

    **User colldown:** None
    </details>

1.  **!soundstest**
    <details>

    **Syntax**: !soundstest $trigger

    where $trigger should be replaced by the sound trigger set on the Dashboard.

    **Function:** Allows testing a specific sound with the new settings after a sound is updated in the dashboard and the script is reloaded

    **Usage:** Caster

    **Cooldown:** None

    **User colldown:** None

    </details>
