### This page will be mostly geared towards osx and the docker-sync require for it.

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

If you don't want homebrew on the machine, you can also get the needed items with other osx package managers.