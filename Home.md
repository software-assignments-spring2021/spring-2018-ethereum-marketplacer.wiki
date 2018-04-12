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

