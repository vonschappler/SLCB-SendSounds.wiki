This is a quick information on how to troubleshoot some of the issues found during the execution of the script. If your issue is not listed here or the solution provided does not work for you, [contact the developer](https://rebrand.ly/vonDiscord) so we can try to find a solution for your specific case.

The most common issue encountered so far and its troubleshooting is listed below.

## Dashboard does not open:

The most common cause for the integrated dashboard not to open is mainly because there is more than a single Python install on the user machine or Python 2.7.13 did not created the necessary enviromental variables in order to work properly.

If you think that's the case, be sure to adjust the user and system variables as displayed below, by placing the correct instalation path as displayed on the images (the images assume that **Python 2.7.13** is installed on the root directory of **D:\\** drive and that the aditional version of Python in the current machine is **Python 3.12**).

1. **User Environment Variables Settings**:

![User Environment Variable](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/user-env.png)

2. **System Environment Variables Settings** :

![System Environment Variable](https://raw.githubusercontent.com/wiki/vonschappler/SLCB-SendSounds/images/system-env.png)

> [!important]
>
> If you use a different operational system other than **Windows**, you may need to check the documentation of your operational system in order to set the environmental variables as displayed above.

## The overlay does not play any sound

If this is happening to you, follow as indicated below:

1. Delete the overlay added to OBS
1. Create a new overlay as indicated in [OBS Settings](./OBS-Settings)
1. Close both OBS and Streamlabs Chatbot
1. Open Streamlabs Chatbot and wait for it to be completed opened (as administrator)
1. Open OBS (as administrator)
1. Try triggering any of the saved sounds

If the steps above still don't work, [contact the developer](https://rebrand.ly/vonDiscord) so we can try to sort that issue, as the problem can be caused by something else specifically related to your computer settings.