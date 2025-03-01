This script depends on a external Python package, called **pygame**. This page will cover the necessay steps for installing and setting up pygame properly, so the script can start properly.

## Checking Python installation

Even though for using scripts in **Streamlabs Chatbot** it's already expected that **Python 2.7.13** is installed and properly setup to communicate with the chatbot application, it's always good to make some check-ups just to be sure everything is working correctly.

To do so, open your preffered shell (terminal application) and type one of the following commands there:

> [!important]
> The symbol on the listed commands `$` is not part of the command - it's just an indicator that this what comes after it should be typed or viewed in the terminal

```powershell
$ py -V
# or
$ python -V
```

If python is installed correctly, you should be able to see on that terminal the following output:

```powershell
$ Python <version_number>
```

where version number is the version of Python currently installed on your computer.

Note that for the script to work, the version number MUST BE **2.7.13**, which means that if you don't have that version installed, you need to install that. If the displayed version for python matches the required version by **Streamlabs Chatbot**, don't close the terminal, as that still is necessary in this setup process.

> [!note]
> Some users may have more than a single version of Python installed on their computer. In this case, to check if Python 2.7.13 is installed and have all the required scripts exposed to the computer system enviroment, it's possible to use the following commands:
>
> ```powershell
> # Checks for any Python version that starts with "2"
> $ py -2 -V
> ```

> [!important]
> If none of the commands above work, it means that during the install process of Python it did not created the required environmental variables that allow the execution of Python commands on terminal. If that is your case, please refer to [this guide](./Troubleshoot.md) on how to enable python commands on terminal.
>
> After following the steps provded in the **Troubleshoot** section, close the terminal and restart the check up steps listed above.

## Download Script Dependencies

After having checked that the Python 2.7.13 is correctly installed, it's now time to prepare your computer for the execution of the script.

As pointed before, this script depends on a external package called **pygame**. Since pygame has gone though many updates along the time, this project uses a specific version of it (for hits being the last one compatible with Python 2.7.13).

Also, **pygame** depends on **Visual Studio C++** libraries for **Python**, so it's necessary to:

1. Download and install the **Visual Studio C++ for Python** clicking [here](https://web.archive.org/web/20190720195601/http://www.microsoft.com/en-us/download/confirmation.aspx?id=44266)
1. Download **pygame version 2.0.3** from [pygame official repository](https://github.com/pygame/pygame/releases/download/2.0.3/pygame-2.0.3.tar.gz) or from [this script repository](https://github.com/vonschappler/SLCB-SendSounds/releases/download/v-1.0.0/pygame-2.0.3.tar.gz).

> [!note]
> For simplification purposes, from this point we'll assume that **pygame** was downloaded inside the the folder **C:\Downloads**. If you have a different default downloads folder or saved the files in a different folder, replace `C:\Downloads` by the folder containing the downloaded files.

---

## Installing **pygame**

On your terminal, lest first check which packages are within your Python installation. For that, type one of the following commands:

```powershell
# IF a single version of python is installed
$ pip list

# If multiple versions of python are installed
$ pip2 list
```

This shoud return a list of all the packages installed, something similar to:

```powershell
# If you get this warning, you can ignore it. This is nothing important and it's displayed because we are using an old version of `pip`.
# This version should not be updated, as any update will cause it not to work with Python 2.7.13
$ DEPRECATION: The default format will switch to columns in the future. You can use --format=(legacy|columns) (or define a format=(legacy|columns) in your pip.conf under the [list] section) to disable this warning.
$ pip (9.0.1)
$ ... (other packages - if any)
```

If on that list you already can see `pygame` and the correct version (2.0.3), nothing else needs to be done and you can close the terminal. Otherwise, type one of the following commands:

```powershell
# IF a single version of python is installed
$ pip install C:\Downloads\pygame-2.0.3.tar.gz

# If multiple versions of python are installed
$ pip2 install C:\Downloads\pygame-2.0.3.tar.gz
```

and wait for the process to be completed (this process can take a few minutes).

---

## Checking pygame installation

When the installation process described above is completed, the following messages will be diplayed on your terminal:

```powershell
$ Processing c:\users\manoe\downloads\pygame-2.0.3.tar.gz
$ Installing collected packages: pygame
$   Running setup.py install for pygame ... done
$ Successfully installed pygame-2.0.3
```

and the installation can be checked using one of the following commands:

```powershell
# IF a single version of python is installed
$ pip show pygame

# If multiple versions of python are installed
$ pip2 show pygame
```

which should return the following output (where `<your_python_27_install_folder>` points to the installation directory for Python 2.7.3):

```powershell
$ Name: pygame
$ Version: 2.0.3
$ Summary: Python Game Development
$ Home-page: https://www.pygame.org
$ Author: A community project.
$ Author-email: pygame@pygame.org
$ License: LGPL
$ Location: <your_python_27_install_folder>\lib\site-packages
$ Requires:
```

> [!important]
> If the above is not displayed on your screen, contact me directly on my discord so we can try to troubleshoot that in a voice call with screenshare.
