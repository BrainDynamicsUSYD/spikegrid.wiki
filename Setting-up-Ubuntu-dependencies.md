This is a rough guide for going from an ubuntu install to getting spikegrid running

commands like `this` or

    this

should be run in the terminal.

First - make sure we are up to date

    sudo apt-get install
    sudo apt-get upgrade

##Virtualbox only

If your install is in a virtualmachine, it might be helpful to install the guest additions.  The best way to do this would normally be to use the package manager.  However, Ubuntu 15.04 has broken this.  As a result, the best way is to go to devices->Insert guest additions CD Image in the virtualbox menu.  This will then ask if you want to install the software in Ubuntu.  Click yes, wait for it to finish then reboot.  Once this is done you can enable the clipboard and the virtualbox window can be resized.

#Dependencies

    sudo apt-get install build-essential libopencv-dev git

#git setup


