# iCode screens

What [iCode](https://github.com/itzmejanak/iCode) looks like now: its pages, sheets and states, taken on a phone, in each of its themes. What they show is sample data.

<table>
<tr><td align="center" valign="top"><a href="dark/README.md"><img src="dark/entry/home/launcher/default.webp" alt="Dark" width="200"></a><br>Dark</td><td align="center" valign="top"><a href="light/README.md"><img src="light/entry/home/launcher/default.webp" alt="Light" width="200"></a><br>Light</td><td align="center" valign="top"><a href="amoled/README.md"><img src="amoled/entry/home/launcher/default.webp" alt="AMOLED" width="200"></a><br>AMOLED</td></tr>
</table>


## How it is kept

`theme/domain/category/page/group/state`, as in the app's code. Dark and AMOLED are the variant Graphite with the accent Lime, light has iCode's own; border lines are off. `tools/capture-screens.py` in [iCode](https://github.com/itzmejanak/iCode) takes the pictures and writes these pages from the lists in `tools/screens`, so change them there. A picture is replaced when its page changes; its history shows how it looked before.
