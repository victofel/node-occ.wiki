Here the steps to build: (I'm still working on that)

## Requirements ##

- Install Homebrew: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

- Install NodeJS: `brew install node`
- Install Node-gyp: `sudo npm install node-gyp -g`
- Install Mocha: `sudo npm install mocha -g`
- Install Cmake: `brew install cmake`
- Install Cmake GUI: `sudo port install cmake +gui` (To install Port, please [click here](https://www.macports.org/install.php)) 
- Install g++: [details] (http://www1.cmc.edu/pages/faculty/alee/g++/g++_mac.html)

##installing cmake (This is for linux, it doesn't work for mac)##
sudo apt-get install cmake cmake-curses-gui g++ build-essential

## Clone the repository and build OCE ##
1. ```git clone --recursive https://github.com/erossignon/node-occ.git```
2. Change directory to node-occ ```cd node-occ```
3. Build OCE: ```sh prepare_build.sh```

**NOTE: In my case, it drops me an error:
`node-occ/oce/src/OSD/gettime_osx.h:81:5: error: redefinition of enumerator '_CLOCK_REALTIME'`
I don't like the solution but I edit the file gettime_osx.h and I delete the enumerator definition.**

Now is a good time to grap a cup of coffee! :)

4. ```npm install```
5. ```node-gyp configure```
6. ```node-gyp build```
7. ```mocha```

cd sample
npm install
node app.js
