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
Windows installation is more tricky because Lethe relies on a module (node-opus) that has to be compiled from source, and Windows isn't exactly the most convenient platform for doing that.

### node.js
First of all, install Node.js using the [installer](https://nodejs.org/en/). Use the latest stable version (the button on the right, 5.3.0 at the time of writing). When installing it, make sure that *all* features are enabled. After installation, test that it works by opening a command prompt and running `node --version` - it should output the version you installed if it was installed successful.

### ffmpeg
FFmpeg is a media encoder used to decode YouTube's audio format and encode it into something Discord can work with. Download the latest Windows **static** build from [here](http://ffmpeg.zeranoe.com/builds/) and extract it somewhere. (You may need to install [7-zip](http://7-zip.org/) in order to be able to extract it). Then, you need the FFmpeg executable path to your PATH environment variable. For instructions how to add something to it, look [here](http://www.computerhope.com/issues/ch000549.htm) - simply put a semicolon at the end and then the full path to the `bin` folder inside the FFmpeg extraction path. you extracted FFmpeg into. To verify that this worked, open a **new** command prompt and run `ffmpeg`. If it worked, you should get some information about FFmpeg and how to get help with using it. (You can ignore this help, Lethe will do the usage for you.)

### node-opus build dependencies
Here comes the complicated part. Install [the node-gyp dependencies](https://github.com/nodejs/node-gyp#installation) (everything in the "On Windows:" part specific to your particular version - you don't need to install node-gyp itself). Make sure you add Python to your PATH by selecting the option in the Python installer (it's disabled by default).

### Lethe itself
You need to clone the Lethe repository using Git to run it. (It's also possible to download the source code directly from Github, however this is not recommended as it will be hard to update it later.) Download [Git for Windows](http://git-for-windows.github.io/) and open the installer. Select "Use Git from the Windows Command Prompt" when it asks you. Keep the next setting at the default and then select "Use Windows' default console window" for the setting after that. Keep file system caching disabled and install it. Then, open a new command prompt again and enter the following command:
```
git clone https://github.com/meew0/Lethe.git
```
Then, install the node dependencies:
```
npm install
```
If you get an error that "`node-gyp rebuild`" has failed, then you haven't installed the build dependencies correctly. Please redo the node-opus dependency instructions above. If it works, you can finally run Lethe:
```
node lethe.js EMAIL PASSWORD API-KEY
```
Replace `EMAIL` with the email address used to create the bot's account and `PASSWORD` with the bot's account password. `API-KEY` can be replaced with a [YouTube API key](https://developers.google.com/youtube/v3/getting-started), but it's optional - if you don't give it one, Lethe will still work, just specific commands won't. If you didn't get any errors while starting it, you're ready to try it out on Discord!