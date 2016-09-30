# What
This repo intends to provide [Grafana](http://grafana.org/) deb packages for Raspberry Pi. These packages are **unofficial** builds, made with as few modifications as possible from the original Grafana [repo](https://github.com/grafana/grafana). In fact, last builds are made with no modification at all.

# Current State
You can use the last [v3.1.1 release](https://github.com/fg2it/grafana-on-raspberry/releases/tag/v3.1.1-wheezy-jessie) for **wheezy and jessie distro on raspberry pi 2 and 3**.

# Doc
Beside install that requires rather straightforward changes, there is nothing specific about these builds. So see the [official doc](http://docs.grafana.org/installation/configuration/).

# Install
## From Github Release
```bash 
sudo apt-get install adduser libfontconfig
curl -L https://github.com/fg2it/grafana-on-raspberry/releases/download/v3.1.1-wheezy-jessie/grafana_3.1.1-1472506485_armhf.deb -o /tmp/grafana_3.1.1-1472506485_armhf.deb
sudo dpkg -i /tmp/grafana_3.1.1-1472506485_armhf.deb
```
## From Bintray Debian Repository
```bash
sudo apt-get install apt-transport-https curl
echo "deb https://dl.bintray.com/fg2it/deb jessie main" | sudo tee -a /etc/apt/sources.list
curl https://bintray.com/user/downloadSubjectPublicKey?username=bintray | sudo apt-key add -
sudo apt-get update
sudo apt-get install grafana
```

# Docker
As a side product, this repo also hosts files I used to create Armhf Docker images `fg2it/grafana-armhf:<version>` which are available on [dockerhub](https://hub.docker.com/r/fg2it/grafana-armhf/).

A convenient way to get the available `<version>` from command line is:
```bash
curl -sS https://registry.hub.docker.com/v2/repositories/fg2it/grafana-armhf/tags/ | python -m json.tool | grep name
```

## Doc
See the [Readme](https://github.com/fg2it/grafana-on-raspberry/tree/master/docker/v3.x#running-your-grafana-container). It is based on the official [doc](https://github.com/grafana/grafana-docker/tree/aff14bd707682870b9d5f2f2b62d2eb09f734923#running-your-grafana-container) with obvious changes.

# DIY
I try to provide extensive notes on how I built the packages. You can find them in the folders. For the current version, have a look at [Readme.txt](https://github.com/fg2it/grafana-on-raspberry/blob/master/wheezy-jessie/README.md) for the debian package. For the docker images, this is less user friendly : see the [Dockerfile](https://github.com/fg2it/grafana-on-raspberry/blob/master/docker/v3.x/Dockerfile) and related scripts in the corresponding [folder](https://github.com/fg2it/grafana-on-raspberry/tree/master/docker/v3.x).