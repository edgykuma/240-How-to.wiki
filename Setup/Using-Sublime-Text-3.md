If you want to work on code on the ECE servers from off campus, see [Working Off Campus](Working-Off-Campus)

Wow you're using Sublime! That's a great choice. Much easier to use than vim (looks at Edric). I'm used to Sublime Text 3, so this guide will reference that version in particular, but I believe Sublime Text 2 is similar enough that the same process should work fine.

You can download Sublime Text 3 from here: https://www.sublimetext.com/3

Note that this is a trial. It never expires, but this is a paid software product. You could theoretically use it indefinitely without paying, but it is ethical to pay for the products and services you use. I plan to, eventually, pay for the product seeing as I've used it for several years now.

Rants aside, you now need Package Control. Follow the directions here: https://packagecontrol.io/installation

Then you want SFTP: https://wbond.net/sublime_packages/sftp/installation

You should set up the ECE server as a profile. Go to `File > SFTP > Setup Server`. Save it with an appropriate name (I use "cmuece") and then fill out the fields in the text file.

I'll put my own here as an example. At the very least you should change the "user" field to your own andrewid and change the "remote_path" field to your own home directory.

```
{
    // The tab key will cycle through the settings when first created
    // Visit http://wbond.net/sublime_packages/sftp/settings for help

    // sftp, ftp or ftps
    "type": "sftp",
    "host": "ece015.campus.ece.cmu.local",
    "user": "deanyons",
    "port": "22",

    "remote_path": "/afs/ece/usr/deanyons/Private/",
    "connect_timeout": 10,
    "keepalive": 120,

    "remote_encoding": "utf-8",
    "save_before_upload": true,
    "upload_on_save": true,
    "sync_same_age": true,
    "sync_down_on_open": true,
}
```

Now to use the server. Go to file > SFTP > Browse Server and click on the server you just created ("cmuece" or whatever you named it). It should prompt you to log in and then you should see a menu with a list of files and folders you can access.

Note that because this SFTPs into the on-campus ECE machines, you will need to use a VPN when trying to work off-campus.

You can download it here: https://www.cmu.edu/computing/software/all/cisco-anyconnect/

Instructions for installing it are here: https://www.cmu.edu/computing/services/endpoint/network-access/vpn/how-to/
