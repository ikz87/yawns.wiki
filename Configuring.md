## `config.ini`
The whole configuration consists of a `general` section containing app-wide configurations and a section for each yawn_type there is.
The default `config.ini` is well commented, but just in case, below are in depth explanations and examples of what I consider to be the more "complex" options in the config file
### General
 __command__

Optional command to run when a yawn is shown. Appname, summary, body, icon_path and urgency are passed as command line argments in that order.
For example, setting it to:
```
command = ~/script.sh
```
Will run the script and pass the previously described command line arguments to it. I personally use this option to play different sounds for certain notifications, like this:
```
#!/bin/sh 

if [[ $2 == "Volume"* ]] 
then
    play -v 0.2 ~/.config/rice_assets/Sounds/volume_notif.wav > /dev/null&
elif [[ $2 == *"Screenshot"* ]] || [[ $2 == *"Flameshot"* ]]
then
    play -v 0.5 ~/.config/rice_assets/Sounds/screenshot_notif.wav > /dev/null&
fi;
```
__mouse-\<button\>-click__

Actions for when clicking a yawn. Can be none, one or multiple of:
- default: Executes the default action
- close: Closes the notification

This options don't take effect when clicking the actual action buttons.

The below options would make a yawn be closed when left clicked, "activated" when right clicked and "activated" and then closed when middle clicked.
```
mouse-left-click = close
mouse-right-click = default
mouse-middle-click = default close
```
### Yawn specific options
__fs_urgency__

Minimum urgency to show the yawn over fullscreen windows.
- 0 = Low
- 1 = Normal
- 2 = Critical

Yawns that have an urgency hint below the specified `fs_urgency` will get hidden when a window is in fullscreen. You can specify the urgency for a notification in `notify-send` with the `-u` flag.

__filters__

Not an actual option, just a set of them. Options with the names __app_name__, __summary__, __body__ will be used as filters to select a yawn_type for notifications that match the values set on those options. __Coming in the next release:__ filters support multiple values and shell-like globbing.

For example, the below config:
```
[media]
app_name = Spotify 

[center]
summary = Volume* Brightness*
```
Would make notifications with the `app_name` "Spotify" be shown as a media yawn and notifications with a `summary` starting with "Volume" or "Brightness" be shown as a center yawn, regardless of the  [yawn_type hint](https://github.com/ikz87/yawns/wiki/Sending-notifications#the-yawn_type-hint).

## `style.qss`
You can style the components of each individual yawn type here. 
The QSS file follows the the [Qt Style Sheet Reference](https://doc.qt.io/qt-6/stylesheet-reference.html), but if you're not doing anything crazy, just treating it as simple CSS should be fine.

If you're experienced with Qt and want to do some more detailed customization, here are the descriptions what every class refers to
| Class | Widget type | Description |
| --- | --- | --- |
| __#\<YawnType\>__ | QFrame | Represents the whole window |
| __#\<YawnType\>Icon__ | QLabel | The notification icon |
| __#\<YawnType\>TextContainer__ | QFrame | The container for the summary and body labels |
| __#\<YawnType\>Summary__ | QLabel | The summary label |
| __#\<YawnType\>Body__ | QLabel | The body label |
| __#\<YawnType\>ButtonsContainer__ | QFrame | The container for the actions and close buttons |
| __#\<YawnType\>ActionButton__ | QButton | A class for all the action buttons a notification might have |
| __#\<YawnType\>CloseButton__ | QButton | Like the one above, but for the close button |
| __#\<YawnType\>Bar__| QProgressBar | The progress bar of the notification |