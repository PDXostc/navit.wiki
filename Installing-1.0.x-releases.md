In order to install release you'll need: 

* A Linux machine
* Standard unix tools like scp
* install.sh (from https://raw.githubusercontent.com/PDXostc/navit/master/install.sh)

#Download the release

Download all rpms from target release (https://github.com/PDXostc/navit/releases) into some directory. The directory will be later used by install.sh script

#Prepare the target

Make sure that you can ssh into app and root user accounts. App account is a bit tricky since you need to set up password first. In order to do that login as root and then

    # passwd app

#Install the release

Use terminal from your Linux distribution. *You have to know Tizen IP address*

    $ ./install.sh -i TIZEN_IP -d /path/to/downloaded/rpms

There's an extra switch in install.sh script that will automatically launch NavIt. 

    $ ./install.sh -i TIZEN_IP -d /path/to/downloaded/rpms -l

    