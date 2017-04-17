### This page will be mostly geared towards osx and the docker-sync require for it.

Docker for Mac doesn't do mounted volumes the way linux does.  It slows everything down about 10 fold.

Therefore, the following OSX specific requirements will be needed to work around that fact:

* unison
* unison-fsmonitor
* fswatch
* docker-sync

This is close to what has to be done to fulfill the osx docker-sync requirement for local file systems:

***

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

`brew install unison`

`sudo easy_install pip`

`sudo pip install MacFSEvents`

`curl -o /usr/local/bin/unison-fsmonitor -L https://raw.githubusercontent.com/hnsl/unox/master/unox.py`

`chmod +x /usr/local/bin/unison-fsmonitor`

`brew install fswatch`

`sudo gem install docker-sync`

***

You may have to `sudo` additional things in that list, or manually manipulate your ruby gems.

I have removed the installs of these items from robot, so if you are experiencing sync issues; it might be due to one of the listed requirements not working correctly.