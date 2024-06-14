Currently, the only extra configuration aside from what the apps individually offer is the accent script.

You can find the configuration file for it in ``~/.config/castle-shell/accent-color``

Assuming you followed the [installation](https://github.com/KCkingcollin/kcs-reasonable-configs/wiki/Installation) instructions correctly then the script should be running already as a user service as ``theme-checker.service``

Simply by changing the primary and secondary values in the ``accent-color`` file you can automatically theme you're entire system (working on a gtk theme, not yet ready)

Here are some resources to help you out:

https://rgbcolorpicker.com/

Once you have your rgb values, you'll need to separate them with single spaces and no comma:

R G B
R G B

example:
```
255 66 165
66 15 42
```

After you save the file you should see the system automatically change the primary and secondary colors.

If you get an error make sure your file looks exactly like the example just with your rgb values instead, no commas, and nothing above 255, or below 0.
