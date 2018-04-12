This is the standard installation to be able to run a development environment for Q&A.

# Setup Instructions

## Get code from Github repo
git clone https://github.com/nyu-software-engineering/ethereum-marketplacer.git

## cd to the repository directory
cd ethereum-marketplacer

## setup npm
npm install

## install ganache
download for your respective machine at: http://truffleframework.com/ganache/

## install truffle
npm install -g truffle

## unbox react
truffle unbox react

## compile
truffle compile 

------ open Ganache application on your computer at this point -------

## migrate truffle
truffle migrate

------ to test if Ganache has connected successfully, check Ganache app and see balances; one should be a bit lower than 100.0 ETH because of gas cost. ------

# To Start Up Web Application

## start IPFS
ipfs init

## change IPFS ports
ipfs config Addresses.Gateway /ip4/0.0.0.0/tcp/9001
ipfs config Addresses.API /ip4/0.0.0.0/tcp/5001

ipfs config --json API.HTTPHeaders.Access-Control-Allow-Methods ‘[“PUT”, “GET”, “POST”, “OPTIONS”]’
ipfs config --json API.HTTPHeaders.Access-Control-Allow-Origin ‘[“*”]’

## setup metamask
copy RPC server from Ganache and paste into MetaMask network Custom RPC field

## OPTION 1
truffle compile
truffle migrate --reset

### install latest stable Node.js (may ask for sudo)
sudo n stable

### update npm
npm update

### set up IPFS daemon
ipfs daemon (will freeze terminal)

### start npm - in different terminal or terminal tab
npm start


## OPTION 2
### alternatively, run the start bash script
./start.sh