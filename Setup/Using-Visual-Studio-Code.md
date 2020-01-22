If you want to work on code on the ECE servers from off campus, see [Working Off Campus](Working-Off-Campus)

A big thank you to the student that posted these instructions! I'm sure it will
come in handy to anyone else that uses VS Code.

## Using SFTP in VS Code
1. Create a folder in your local machine that you want to synchronize a
   directory on the ECE machines with.
2. Open that folder in VS Code, and hit F1.
3. Type `sftp` and choose "SFTP: Config".
4. Save your `sftp.json` file as:
```json
{
    "name": "SOME NAME",
    "host": "ece001.campus.ece.cmu.local", // choose between 001 and 031
    "protocol": "sftp",
    "port": 22,
    "username": "ANDREWID",
    "remotePath": "/afs/ece.cmu.edu/usr/ANDREWID/Private/YOUR_240_FOLDER",
    "uploadOnSave": true
}
```
Make sure you fill the `name`, `host`, `username`, and `remotePath` fields with
the correct values for your uses.

Note that because this SFTPs into the on-campus ECE machines, you will need to use a VPN when trying to work off-campus.

You can download it here: https://www.cmu.edu/computing/software/all/cisco-anyconnect/

Instructions for installing it are here: https://www.cmu.edu/computing/services/endpoint/network-access/vpn/how-to/

## Using SSHFS on VS Code
1. Install plug-in: https://marketplace.visualstudio.com/items?itemName=Kelvin.vscode-sshfs
2. Open the command pallet (Ctrl + Shift + p) and select "SSH FS: Create a SSH FS configuration"
3. At the "Create new Configuration" screen, enter in a name for this configuration.

![](https://i.imgur.com/loZ94dJ.jpg)

4. At this point, we want to fill out the following fields:

4.a Host: The server address (Where XX is some number between 00 and 31)

![](https://imgur.com/RkPpGQ6.jpg)

4.b Root: This just makes it easier for us to get to our own files more quickly

![](https://imgur.com/xvzccHe.jpg)

4.c Username: We use this for logging in

![](https://imgur.com/v3tT0eI.jpg)

4.d Password: Whenever you connect, you will be prompt for the SSH password. (Unadvised: You can actually enter your password here so you won't get prompted every time you connect, but keep in mind that it'll be stored in plaintext in the configuration)

![](https://imgur.com/bPKHrbV.jpg)

5. Save the configuration
6. To connect, open the command pallet (Ctrl + Shift + p) and select "SSH FS: Connect as Workspace Folder"
7. When prompted, enter your password. Your workspace folder should be loaded on the left:
![](https://imgur.com/RvJgtU5.jpg)
8. Congratulations! You have connected to the ECE machine. Saving in VS Code should automatically sync the file to the server

## For Windows Users: Setting up a linux terminal
If you are on windows, and you want a better VS Code terminal, you should set up the Windows Subsystem for Linux and link it to your VS Code. After setting up SSH according to the guide, you can then use the terminal to run all the commands you need from one place, allowing you to neatly work with everything you need all within VS Code.

![](https://i.imgur.com/svErY7U.jpg)

Follow the instructions here to set it up: https://code.visualstudio.com/docs/remote/wsl