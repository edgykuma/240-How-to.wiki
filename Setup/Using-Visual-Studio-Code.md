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
