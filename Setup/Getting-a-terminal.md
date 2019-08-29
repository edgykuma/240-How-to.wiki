The work you do in this class (and many of the ECE/CS classes at CMU) will
involve a (Unix) terminal one way or another. If you don't have a working
terminal environment, this page will serve to help you with that.

If you already have a terminal you like/have been using, go ahead and skip this
page.

Before we begin, go to the setup for your operating system:
- [Mac OS](#mac-os)
- [Linux](#linux)
- [Windows](#windows)

# Mac OS
As Mac OS is already a Unix system, you should already have a terminal ready to
go at `Applications/Utilities/Terminal` (or type `terminal` into Spotlight to
save some time).

The builtin terminal is perfectly sufficient for your needs, but if you want to
configure it more to your liking there are other third-party terminals out there
you may use. Personally I'm a fan of [iTerm2](https://www.iterm2.com/), but as
with everything YMMV.

# Linux
Like Mac OS, you already have a perfectly functional Unix terminal. Simply
search for `terminal` in your application menu and the first result should be
the right one.

# Windows
In the past, getting a Unix environment on Windows can be...troublesome.
Thankfully Microsoft has addressed this and added a Windows Subsystem for Linux
(WSL).

The [official guide linked here](https://docs.microsoft.com/en-us/windows/wsl/install-win10)
is fairly comprehensive, and should get you up and running to run Ubuntu on your
machine.

But if you're too lazy to click a link, here's an (abridged) guide:
1. Hit the "Windows" key and type `powershell`.
2. Click on the option to open "Windows PowerShell" *as an adminstrator*.
3. Type ```Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux```
into Powershell.
4. Restart your computer if prompted.
5. Open up the Microsoft store, and search for "ubuntu".
6. Install Ubuntu on your machine, open it up and proceed with the on-screen
   instructions.

That should be all you need to get a Unix terminal running on Windows.
Personally I use a different terminal that looks and runs a little nicer, but
the setup for that is a bit involved. Come by my (Edric's) office hours and I
can help you set it up :-)

# Next step
Now that you have a terminal, we can go ahead and [set up X11
forwarding](/Setup/Setting-up-X11-forwarding).
