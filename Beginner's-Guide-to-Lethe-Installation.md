# Beginner's Guide to Lethe Installation

So you're running a Discord server and want to get some music in your voice channel, but you're completely new to running Discord bots? Be warned, it's *not easy at all* and even though I tried to simplify this guide as much as possible, it might still be confusing.

## A Server to Run On
First of all, you need a server to run Lethe on. ***This is NOT your Discord server***. Lethe is just a program that runs on a computer somewhere and pretends to be someone talking on Discord, so it *needs* a computer that it can run on. I agree that it would be nice if you could simply run your bot on your Discord server, but that's not how it works. The computer on which a *service* (Lethe is called a service because it runs in the background, without a user interface) runs on is called a *server*. You can run Lethe on your own computer at home, or if you understand what that is, on a VPS or a similar kind of hosted server (with sufficient memory). Note that Lethe will only be online while it's also running on your computer.

## An Account For Your Bot
While Lethe can run on your own Discord account, I don't recommend it because it's probably confusing to the people who are gonna use your bot eventually. Fortunately, creating a Discord account is super easy and you've probably done it already. Just choose any username (it doesn't necessarily have to be Lethe, just give it any name you like such as "DJ Bot", "Music Bot" or whatever) and any password and make sure you write them down somewhere, you'll need them later. Also, once you've created your account, you should join the server you want Lethe to run in - Lethe doesn't automatically join your server, it just interacts with servers it is in already.

Now it's time for the actual installation. There's a large difference based on the operating system you're running on. Click [here](https://github.com/meew0/Lethe/wiki/Beginner's-Guide-to-Lethe-Installation#windows) if you're running Windows, or just keep on reading if you're running Linux. OSX is not supported, as I don't have a device to test it on, but I assume the process would be similar to the Linux one. (If anyone does, please test it and tell me how it works!) If you're getting a VPS or setting up a new computer for Lethe, I **highly** recommend Linux - installation on Windows is much more complicated.

## Linux
You're running Linux? Congratulations! You're in luck, you don't have to deal with the error-prone installation of enormous programs. I will be writing this guide from a Ubuntu/Debian/Linux Mint point-of-view, so I'll only show package installation using apt - if you're on something else, just use another package manager, if the package names differ, just use Google.

### node.js
Lethe runs on another piece of technology called **node.js**. It runs a language called JavaScript, which is usually used in the browser to make fancy interactive websites, outside of the browser. Lethe can *technically* run on node versions `4.0.0` and above, but I only officially support the latest node 5. Here's how to install them: https://github.com/nodesource/distributions#installation-instructions

### A build environment
This is the main problem on Windows, but it's not at all one on Linux. You need some programs that can be used to compile other programs Lethe needs. This is preinstalled on most distros; on Ubuntu-based ones you can simply do:
```
sudo apt-get install build-essential git
```

### ffmpeg
Lethe uses a program called ffmpeg to transcode videos. This makes it possible to turn almost any kind of audio and/or video stream into the specific kind of audio stream Discord requires. If you're on an Ubuntu version >= 15.04 (wily), Debian or new versions of Linux Mint, you can simply run `sudo apt-get install ffmpeg` and it will be installed. If you're on Ubuntu 14.04 or lower versions of Linux Mint, use these commands:
```
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get update
sudo apt-get install ffmpeg
```
Ubuntu 14.10 or versions below 14.04 are unsupported, but you can probably still find instructions on Google.

### opus
The final piece of the dependency puzzle is opus, which is a way to encode audio that Discord requires. Installation is super easy:
```
sudo apt-get install libopus-dev
```

### Lethe itself
First of all, you need to download Lethe from GitHub:
```
git clone https://github.com/meew0/Lethe.git
```
This will create a new directory called `Lethe`. Change into it using `cd Lethe` and then install required node modules. Firstly, install node-opus as there are often problems with its installation:
```
npm install node-opus
```
If there are any errors, you probably did one of the previous steps wrong. Try again, and if it works, install the rest using:
```
npm install
```
Now you're ready to run Lethe! Run the following command:
```
node lethe.js EMAIL PASSWORD API-KEY
```
Replace `EMAIL` with the email address used to create the bot's account and `PASSWORD` with the bot's account password. `API-KEY` can be replaced with a [YouTube API key](https://developers.google.com/youtube/v3/getting-started), but it's optional - if you don't give it one, Lethe will still work, just specific commands won't. If you didn't get any errors while starting it, you're ready to try it out on Discord!

## Windows