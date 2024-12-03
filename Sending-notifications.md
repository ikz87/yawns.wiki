There are a lot of alternatives out there, but we'll be using the `notify-send` coreutil as it has everything we need.

A standard noitification with `notify-send` looks like the following:
```
notify-send <summary> <body> -i <path_to_image> -r <replace_id>
```
See notify-send's __man page__ for more information.

What we're interested in are notification hints. From the [freedesktop.org specifications](https://specifications.freedesktop.org/notification-spec/1.2/hints.html): "Hints are a way to provide extra data to a notification server that the server may be able to make use of".

In `notify-send`, you can specify a custom hint in the following way:
```
notify-send Hello -h <hint_type>:<hint_name>:<hint_value>
```

Yawns supports two custom hints: __value__ and __yawn_type__.

## The yawn_type hint
This hint of type `int` tells Yawns which yawn type to use. Values are used as shown in this table:
| Yawn type               | Value |
|   ---                   |  ---  |
| Corner yawn | 1 |
| Center yawn | 2 |
| Media yawn | 3 |

So for example, you can send a center yawn like this:
```
notify-send "Hello" "This is a center yawn" -h int:yawn_type:2
```
![image](https://github.com/user-attachments/assets/04c51dde-c96d-40bd-9308-e81a48fb7bff)

## The value hint
Sort of standardized `int` hint for displaying a progress bar in notifications. You can use it like this:
```
notify-send "Hello" "This thing below is a progress bar" -h int:value:50
```
![image](https://github.com/user-attachments/assets/fe8cccc4-1351-4f39-996e-06d1bd1bc644)

The value of this hint can be a number from 0 to 100.

## Markup
Both the summary and body of the notification support markdown, just pass it as a string in their corresponding arguments:
```
notify-send "<p style=\"font-size: 5px\">A summary with a small font</span>" "<p style=\"font-size: 30px\">A body with a large font</span>"
```
![image](https://github.com/user-attachments/assets/62d2b122-2377-4290-831b-897a82d66405)

You can check the supported HTML subset [here](https://doc.qt.io/qtforpython-5/overviews/richtext-html-subset.html#supported-html-subset).
