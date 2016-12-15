Here the steps to build: (I'm still working on that)

## Requirements ##

1. Install Homebrew: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. Install NodeJS: `brew install node`

3. Install Node-gyp: `sudo npm install node-gyp -g`

4. Install Mocha: `sudo npm install mocha -g``

#installing cmake (This is for linux, it doesn't work for mac)
sudo apt-get install cmake cmake-curses-gui g++ build-essential

## Clone ##

1. ```git clone --recursive https://github.com/erossignon/node-occ.git```

cd node-occ
sh prepare_build.sh
npm install
node-gyp configure
node-gyp build
mocha







# installing nodejs and gyp utility to build extensions
sudo apt-get install nodejs npm
sudo npm install node-gyp -g
sudo npm install mocha -g

#installing cmake
sudo apt-get install cmake cmake-curses-gui g++ build-essential
