**Note**: WikidPad up to version 2.3 is coded in Python2. But Python2 is deprecated since 2020. 
So it is increasingly difficult to get WikidPad running on newer systems, especially if they no longer ship Python2 in parallel to the current Python3. 
We are trying to find a solution for this. The new WikidPad 2.4 (still in alpha stage) is one of them.

# Installing on Linux Mint 20

_Linux Mint 20_ still has Python 2 on board. So it's easy to get WikidPad running here. I recommend version 2.3 for now.

## Download WikidPad

_WikidPad 2.3rc02 source code_ from: http://wikidpad.sourceforge.net/

Direct link: [wikidPad 2.3rc02 source code](https://github.com/WikidPad/WikidPad/archive/WikidPad-2-3-rc02.zip)

for example into your _Downloads_ directory.

## Create a directory for software on your system, e.g. _sw_

`mkdir -p ~/sw`

## Unzip the source code there

`cd ~/sw`

`unzip ~/Downloads/WikidPad-WikidPad-2-3-rc02.zip`

## Start WikidPad (first try)

`cd ~/sw/WikidPad-WikidPad-2-3-rc02`

`python2 WikidPad.py`

That probably gives an error:

```
Traceback (most recent call last):
   File "WikidPad.py", line 1, in <module>
    import WikidPadStarter
  File "/home/dozent/sw/WikidPad-WikidPad-2-3-rc02/WikidPadStarter.py", line 101, in <module>
    import wx
ImportError: No module named wx
```

That means: There is some Python modules missing on the system.

## Find out possible installation candidates

`apt list "py*wx*"`

```
python-wxgtk-media3.0/focal 3.0.2.0+dfsg-8build1 amd64
python-wxgtk-webview3.0/focal 3.0.2.0+dfsg-8build1 amd64
python-wxgtk3.0-dev/focal,focal 3.0.2.0+dfsg-8build1 all
python-wxgtk3.0/focal 3.0.2.0+dfsg-8build1 amd64
python-wxtools/focal,focal 3.0.2.0+dfsg-8build1 all
python-wxversion/focal,focal 3.0.2.0+dfsg-8build1 all
python3-wxgtk-media4.0/focal 4.0.7+dfsg-2build1 amd64
python3-wxgtk-webview4.0/focal 4.0.7+dfsg-2build1 amd64
python3-wxgtk4.0/focal 4.0.7+dfsg-2build1 amd64
```

## Install the missing software

`sudo apt install python-wxgtk3.0`


## Start WikidPad (second try)

`python2 WikidPad.py`

**Success!**

## Create a starter script for WikidPad

`mkdir -p ~/bin`

`nano ~/bin/WikidPad`

```
#!/usr/bin/env bash
cd ~/sw/WikidPad-WikidPad-2-3-rc02
python2 WikidPad.py
```

`chmod u+x ~/bin/WikidPad`

## Create a desktop starter

For convenience you might want to have an icon on your desktop for starting WikidPad.

How to do this depends on your desktop environment. Just point the starter icon to the above created script.

## Known issues

At least [#60 - Screen refresh/repainting problem](https://github.com/WikidPad/WikidPad/issues/60)  applies for WikidPad on Linux Mint. A workaround is posted in [#60](https://github.com/WikidPad/WikidPad/issues/60).


# Installing on Fedora Linux

WikidPad 2.2 and 2.3 are running fine on Fedora up to F31. At least on F33 I'm not yet able to make it work. 
Missing Python2, missing wxPython-3 and other problems. When there are more infos or a solution I'll post it here.

