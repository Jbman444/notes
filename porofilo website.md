porofilo website
========================

in this work day we are attempting to learn how to use astro to make my portfilo to show my simulations and projects and my design language


## Details


## Steps

https://docs.astro.build/en/tutorial/1-setup/2/

## Commands
installing nodejs in my linux computer ubuntu
sudo apt install nodejs
check the version of node.js
node -v

my version 
jorge@jorge-ThinkPad-T480:~/Documents/website$ node -v
v18.19.1


npm install -g npm

install nvm 
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install node 

nvm alias default node

jorge@jorge-ThinkPad-T480:~/Documents/website$ nvm install node
Downloading and installing node v25.8.0...
Downloading https://nodejs.org/dist/v25.8.0/node-v25.8.0-linux-x64.tar.xz...
#################################################################################### 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v25.8.0 (npm v11.11.0)
Creating default alias: default -> node (-> v25.8.0)
jorge@jorge-ThinkPad-T480:~/Documents/website$ nvm alias deafault node
deafault -> node (-> v25.8.0)
jorge@jorge-ThinkPad-T480:~/Documents/website$ node -v 
v25.8.0
jorge@jorge-ThinkPad-T480:~/Documents/website$ npm -v
11.11.0
jorge@jorge-ThinkPad-T480:~/Documents/website$ 

## Starting to work with astro
npm create astro@latest





using temple from astro website

researching trame to try and figure out how to include my 3d models into the website

https://github.com/Kitware/trame?tab=readme-ov-file


Instead of trame lets rely on three.js, let pyvista or paraview do the preprocessing