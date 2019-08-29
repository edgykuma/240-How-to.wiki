X11 is a windowing system used primarily to display a GUI, which can be done
over SSH. Because this class makes extensive use of VCS's waveform viewer and
Quartus (both of which are GUIs), being able to use X11 forwarding when working
remotely can be extremely convenient.

Like the [previous page](/Setup/Getting-a-terminal), if you already have X11
forwarding set up go ahead and give this page a skip.

Once you've set up X11 on your computer, turn on X11 forwarding using the `-Y`
option such that your SSH command is so:
```bash
ssh -Y $USERNAME@$HOST
```
The page for [setting up your SSH config](/setup/Creating-SSH-shortcuts) will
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

# Next step
Now we can [set up our SSH shortcuts](/setup/Creating-SSH-shortcuts).
