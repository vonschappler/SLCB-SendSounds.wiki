This script was made with the intention of helping those who wish to separate sound effects audio sent by Streamlabs output to a different channel inside **OBS Studio**.

## Motivation:

It's well known that Streamlabs Chatbot allows streamers to enable song requests as well as play sound effects using commands on stream. Both audio outputs, though, are sent to the same channel, which can cause one of the possible "complications"

1. Audio overlap between the song request and the sound effects
2. No audio effects being played if the streamer opt-in for not saving a specific track on their VODs to prevent clips and other features from **Twitch** to be played with Copyrighted songs

With this in mind, this script was created per request for the streamer [Gwennsday](https://twitch.tv/gwennsday), so they could still have their sound effects played on clips and VODs while keeping them clear of Copyrighted songs.

### What the script will do:

- Simulate a **faux-audio channel** to be added to your track list on **OBS** to separate sound effects added to it from all other audio sent on stream by **Streamlabs Chatbot**
- Send any sound effect added to it's database, when trigger by a command, to an invisible overlay, which functions as the **faux-audio channel**

### What the script won't do:

- Prevent the overlapping audio mentioned

---

## Features:

- Bot commands to manage script and database of audio files
- Better user interface (GUI) made with Python Tkinter to allow easy configuration of the script
- Auto creation of sound effects commands with just a few clicks
- Customization of individual sound effects
- Connection to custom commands created inside the **Commands** tab of **Streamlabs Chatbot**
