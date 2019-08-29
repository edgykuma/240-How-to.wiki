Home stretch! Thankfully this is the easiest step by far.

In order to properly use the tools in this class (namely VCS and Quartus), we
have to add these programs to your `PATH`.

1. First, **SSH into an ECE machine**. If you did the previous step in setup,
   this should be easy-peasy.
2. Edit your `.bash_profile` using `vim ~/.bash_profile` and add the following
   to the *top* of the file:
```
if [ -f $HOME/.bashrc ]; then
    source $HOME/.bashrc
fi
```
3. Edit your `.bashrc` with `vim ~/.bashrc` and add the following:
```
source /afs/ece.cmu.edu/class/ee240/bin/setup_240
```
4. Exit out of the SSH session, and SSH into an ECE machine again.

If everything worked, you should be able to run all of the following:
```bash
which vcs
which quartus
which handin240
```
and they should print out the path to these programs. If any of them print
something along the lines of `/usr/bin/which: no ... in ...` then something
wasn't set up correctly.

# Next step
You're done! That should be all the setup you need for work in 240. I recommend
looking at the FAQ in case you run into other issues. If you ran into any
problems during setup, then ask a question on Piazza, or drop by office hours.
We're **always** here to help, and don't you forget that.

TODO link FAQ
