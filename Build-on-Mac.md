Here the steps to build: (I'm still working on that)

## Requirements ##

- Install Homebrew: 

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

- Install NodeJS: 
```
brew install node
```
- Install Node-gyp: 
```
sudo npm install node-gyp -g
```

- Install Mocha: 
```
sudo npm install mocha -g
```

- Install Cmake
```
brew install cmake
```

##installing cmake (This is for linux, it doesn't work for mac)##
sudo apt-get install cmake cmake-curses-gui g++ build-essential

## Clone the repository and build OCE ##
1. ```git clone --recursive https://github.com/erossignon/node-occ.git```
2. Change directory to node-occ ```cd node-occ```
3. Build OCE: ```sh prepare_build.sh````
4. ```npm install```
5. ```node-gyp configure```
6. ```node-gyp build```
7. ```mocha```
