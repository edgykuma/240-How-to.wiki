X11 is a windowing system used primarily to display a GUI, which can be done
over SSH. Because this class makes extensive use of VCS's waveform viewer and
Quartus (both of which are GUIs), being able to use X11 forwarding when working
remotely can be extremely convenient.

Like the [previous page](Getting-a-terminal), if you already have X11
forwarding set up go ahead and give this page a skip.

Once you've set up X11 on your computer, turn on X11 forwarding using the `-Y`
option such that your SSH command is so:
```bash
ssh -Y $USERNAME@$HOST
```
The page for [setting up your SSH config](Creating-SSH-shortcuts) will
largely make this step unecessary.

Choose your operating system:
- [Mac OS](#mac-os)
- [Linux](#linux)
- [Windows](#windows)

# Mac OS
Getting X11 setup is fairly straightforward--chances are you already have it
installed. You may already have XQuartz in `Applications/Utilities/XQuartz`. If
not, then you can [download it here](https://www.xquartz.org/) and install. Make
sure you restart your computer after installing.

# Linux
If memory serves, X11 should already be set up on most Linux distributions.
Correct me if I'm wrong, but chances are if you're on a distro that doesn't have
it set up, you're ~~probably~~ definitely a more advanced user than I am.

# Windows
There are many X11 servers for Windows out there due to a lack of official
support, so if you can find one that works for you then go for it. I use
[VcXsrv](https://sourceforge.net/projects/vcxsrv/), so this guide will focus on
that.

Just open the link to their download page and install. Once that is installed,
you'll want to edit your `/etc/environment` by typing
```bash
sudo vim /etc/environment
```
and add the following line to it:
```
DISPLAY="localhost:0"
```
save and quit. If you're unsure how to use Vim, I'll leave the general learning
to you and the Internet. Of course, drop by office hours and we'll be more than
glad to answer your questions. Regarding the above, here's the Vim commands
you'll need to know for the edit:
1. `sudo vim /etc/environment` to open the file in Vim, using `sudo` permissions
   (this is like running a program as an administrator).
2. In the opened file, press `I` (note the **capital** `I`), and type in the
   `DISPLAY=...` command from above.
3. Press `esc` to exit Insert Mode, then type `:wq` and hit `enter`. This will
   save your changes and exit Vim.

That should be all you need to do to setup X11 forwarding on Windows. Don't
forget to restart your Unix terminal before actually trying it out.

It is worth noting that **whenever you want to use X11 forwarding, you must open
VcXsrv before SSHing**.  A mild inconvenience, but that is the price us Windows
plebs must pay.

## Issues with WSL2
If you're running into issues with X11 forwarding in WSL2, this section may be 
useful to you. Many thanks to the student on Piazza for pointing this out!

Reference: https://stackoverflow.com/questions/61110603/how-to-set-up-working-x11-forwarding-on-wsl2

**This guide assumes you have WSL2 set up, [as per this page](https://github.com/edgykuma/240-How-to/wiki/Getting-a-terminal#windows)**.

### Unblock incoming connections to access the X11 server
1. Open Windows Security (Windows Defender) > Firewall & network protection
1. Open "Allow an app through firewall"
1. Scroll down until you see "VcXsrv windows xserver"
1. Make sure BOTH private and public are enabled (you might have to unlock the setting by clicking "Change settings")

### Fix forwarding on WSL2
1. Open ~/.bashrc (on your WSL environment) and add the following lines to the bottom:
```
export DISPLAY=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null):0
export LIBGL_ALWAYS_INDIRECT=1
```
1. Save and exit
1. In your terminal, reload the bashrc with the command (without $): 
```bash
$ source ~/.bashrc
```

### Start X11 server with specific settings
1. Run XLaunch (vcxsrv)
1. On the third page of the configuration, make sure to tick "Disable access control"
1. Finish setup and start the x server

# Speeding up X11
You may notice that opening those X11 windows on your laptop can be
quite...*slow*. As you can imagine when working with GUIs like Quartus and the
waveform viewer this can get frustrating. Try dragging signals around the
waveform viewer and you'll see what I'm talking about. Thankfully this can be
improved. Not fixed completely, but improved.

If you followed the steps in the [SSH shortcut
setup](Creating-SSH-shortcuts) page then we'll just be adding a few lines
to your `.ssh/config` file.

First open it up
```bash
vim ~/.ssh/config
```

and in the block where you defined
```
Host cmu ece ece.campus
ForwardX11 yes
ForwardX11Trusted yes
User $ANDREWID
```

you'll want to add lines so that it looks like this:
```
Host cmu ece ece.campus
ForwardX11 yes
ForwardX11Trusted yes
User $ANDREWID
Cipher chacha20-poly1305@openssh.com
Compression yes
```

Save and quit. I find that these significantly speed up the X11 stuff for me,
but like a lot of things computers, your mileage may vary.

# Next step
Now we can [set up our SSH shortcuts](Creating-SSH-shortcuts).
