This set of instruction is going to help you on adding and setting **OBS** to use the script.

### Adding the Overlay

Adding the overlay to use with this script works as adding any overlay on it. But in order to provide a better set of instructions to maximize the compatiblity between the script and **OBS**.

> [!note]
>
> Remember that the order how the applications **Streamlabs Chatbot** and **OBS** are opened may affect in the final result. **ALWAYS** open the chatbot before opening OBS!

1. Right-click on the script name `[SLCB] SendSounds` on the **Scripts** tab on **Streamlabs Chatbot** and select the option `Insert Api Key`
2. Select the scene where you want to add the overlay
3. Add a new Browser Source on **OBS** on the selected scene with the name you want

![New scene](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/new-scene.png)

4. On the source properties, make sure that:
   1. The option `Local file` is unchecked
   1. The option URL has a value that matches the format:
      `file:///C:/SLCB/Services/Scripts/SLCB_SendSounds/SendSounds-Overlay/sendsounds.html`
      replacing `C:/SLCB/` by the directory where your chatbot application is installed
   1. Both `Width` and `Height` are set to `1`
   1. The option `Control audio via OBS` is chekced
   1. The option `Refresh browser scene when scene becomes active` is checked
   1. Everything else is set as default

![OBS settings](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/properties.png)

5. Set the volume level of the source created to the maximum value (0db)

![Volume level](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/volume.png)

6. Adjust the tracks settings in a way it would play on both stream and VODs inside OBS, making sure to organize your audio tracks on the settings. An example of those settings is displayed below.

![Settings A](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/obs-settings_a.png)

![Settings B](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/obs-settings_b.png)
