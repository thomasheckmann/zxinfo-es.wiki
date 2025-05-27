# How to create the Elasticsearch instance for ZXINFO

Basic requirements:

* [Docker Desktop](https://www.docker.com/get-started/)
* nodeJS v18
* (optional) [nvm](https://github.com/nvm-sh/nvm) - for managing multiple version of nodeJS

## Creating the Elasticsearch instance for ZXInfo API requires the following steps:

* populate mariaDB with latest ZXDB
* create JSON for all entries
* update JSON with pre-generated screenshots (convert from SCR to PNG/GIF)
* calculate md5hash for all files in ZXDB (for filecheck endPoint)

## Setup NodeJS environment
The programs needed to create the data files, needs to know what version of ZXDB it's building for - as well as what was the last published version.

Editing the file **zxinfo-es/.env** to match new version of ZXDB and make environment ready to build:
```
vi ~/Public/ZXINFO/zxinfo-es/.env
cd ~/Public/ZXINFO && source ./setENV.sh && echo $ZXDB_NEW

# in case nvm is used, make sure the correct version of nodeJS is being used. Currently the v18.x is being used
nvm use v18.20.3
```
Check $ZXDB_NEW is set correct

Create new directory for generated files for this release:
```
mkdir ~/Public/ZXINFO/zxinfo-data/release-$ZXDB_NEW
```

# Populate mariaDB with latest ZXDB
NEEDS REWRITE

