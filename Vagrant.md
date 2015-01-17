We have the option to use Vagrant when developing some of our apps. If you're unfamiliar with Vagrant, its a headless (no GUI) virtual machine which can be controlled completely from the command line. The big advantages of doing this are 

1. Everyone who uses it has the same environment (literally), so "why doesn't this work" is easier for us to fix.

2. You don't have to clutter your computer with dependencies and extra stuff you won't use otherwise. Everything is contained in the VM, nothing is left on the host system.

You do need to have vagrant installed on your system to use this. Go to https://www.vagrantup.com/ and follow the steps to download for your system. 
> NB: Most Linux distros have vagrant in their repos, however they are somewhat out of date, so its recommended to download the .deb or .rpm from their site instead

Once its installed, cd to the repo folder and run `vagrant up` in your terminal. It will take a few minutes to download the box and install dependencies. Once its done, running `vagrant ssh` will ssh into the virtual machine. The repo is inside the home folder, and all necessary ports have been forwarded, so once you start the app, going to http://localhost:<port> will forward to the VM. 

Note that the repo folder is now shared between the VM and the host, so you can edit the files as normal, and the host will pick up on those changes. nodemon comes in handy here, as do grunt watch tasks (and we install both by default in the VM for you)

If you have any questions, Vagrant has [great documentation](https://docs.vagrantup.com/v2/). Otherwise, hop on [#codevine on Freenode](irc://chat.freenode.net/#codevine) and ask there.