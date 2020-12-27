# Frequently Asked Questions

### RPi not shutting down?!!? Getting a strange `Interactive Authorization` thing
Ouch, maybe [this](https://youtu.be/dQw4w9WgXcQ) could help. If not, [this](https://askubuntu.com/questions/168879/shutdown-from-terminal-without-entering-password) surely could do the trick.

### MagicMirror instance isn't rebooting!!! HEEELP!!
[Chill](https://youtu.be/d-diB65scQU), probably you don't have PM2, or you had a issue with it's installation. See [MM Wiki](https://github.com/MichMich/MagicMirror/wiki/Auto-Starting-MagicMirror) and [118](https://github.com/Jopyth/MMM-Remote-Control/issues/118#issuecomment-719102995)

### My MagicMirror screen isn't turning off
You'll probably have to set a [Custom Command](https://github.com/Jopyth/MMM-Remote-Control/wiki/Custom-Commands#reserved-commands). Triple check if the commands you're adding does what they're supposed to do. If `monitorStatusCommand` isn't correctly placed, the `toggle` function would not work!

### I can't change anything in my mirror!
This could be because you didn't set an [ApiKey](https://github.com/Jopyth/MMM-Remote-Control/wiki/API#authentication) and [SecureEndpoints](https://github.com/Jopyth/MMM-Remote-Control/wiki/API#secure-endpoints) it's blocking you out. If that's not the issue, please submit an [issue](https://github.com/Jopyth/MMM-Remote-Control/issues).

### MagicMirror cannot start?? Black screen of death or something..
Must be an error in your config file or custom menu file. To check if you're doing everything right, check [this page](https://jsonformatter.curiousconcept.com/).

### The installation does strange things
Maybe your installation of MM isn't the [common one](https://docs.magicmirror.builders/getting-started/installation.html#manual-installation), please use the docs for every installation. We should focus in problems from one installation, because there're hundreds of them out there. Anyways, you could fill a [question issue](https://github.com/Jopyth/MMM-Remote-Control/issues/new?assignees=&labels=question&template=Question.md&title=) and we'll try to help you.

### I wanna post an issue, but I don't know how to see the logs
Every time you issue `npm start`, a bunch of code randomly shows up inside the terminal, that's the log!
Alternatively, if you use PM2, you can use `pm2 logs` to see them. Full logs can be shown by using `pm2 logs` and restarting the MM instance. Remember to hide every personal matter when posting a log somewhere.