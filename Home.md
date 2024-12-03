<h1>Home</h1>

<h2> Getting started </h2>

After installing by using the provided script (`install.sh`) or the [AUR package](https://aur.archlinux.org/packages/yawns), you can run `yawns` in a terminal to test things out. You might have to stop any other notification manager you may have running in the background. 

![image](https://github.com/user-attachments/assets/b1a1d39a-6813-4939-b847-8fd7f1b38f8c)

When first running Yawns, it will create a copy of the default `config.ini` and `style.qss` files in `~/.config/yawns`. This will be your config directory.

You can also manually specify a different path to load the config and style from, see `yawns -h.

With Yawns running, you can test things out by sending a notification:
```
notify-send Hello
```
![image](https://github.com/user-attachments/assets/62860661-e8b0-4619-9bbd-829cc38eebaa)

