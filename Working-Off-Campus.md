You need to be on a CMU network to access the ECE servers. This means, if you want to submit your work, edit code on the servers, compile using VCS, or a number of useful things, you need to either be on campus, connected to the campus network somehow. There are two main methods of doing this. One using the Cisco AnyConnect VPN. This is a VPN provided by CMU. This VPN software is NOT SECURE. It is a convenient tool but will not protect your internet traffic as a typical VPN would.

You can download it here: https://www.cmu.edu/computing/software/all/cisco-anyconnect/

Instructions for installing it are here: https://www.cmu.edu/computing/services/endpoint/network-access/vpn/how-to/

The other method is SSH Tunneling
The main idea behind SSH Tunneling is to first SSH onto a CMU server that can be SSHed from anywhere, then SSHing from that server to the ECE servers. From the ECE servers' perspective, you are accessing from the first CMU server that you SSHed onto.

This can be done manually, SSH onto unix.andrew.cmu.edu, then SSH from there to ece0XX.campus.ece.cmu.local

A more convenient way to do this however is to create an SSH shortcut. See [Creating SSH Shortcuts](Setup/Creating-SSH-Shortcuts) for more details.