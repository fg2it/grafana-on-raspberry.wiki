# What
This repo intends to provide [Grafana](http://grafana.org/) deb packages for Raspberry Pi. These packages are **unofficial** builds, made with as few modifications as possible from the original Grafana [repo](https://github.com/grafana/grafana). In fact, last builds are made with no modification at all.

# Current State
For **raspberry pi 2 and 3** (wheezy, jessie zdn stretch distro), you can use the last stable [v4.5.2 release](https://github.com/fg2it/grafana-on-raspberry/releases/tag/v4.5.2) or the last stable [v3 release](https://github.com/fg2it/grafana-on-raspberry/releases/tag/v3.1.1-wheezy-jessie).

For **raspberry pi 1** (wheezy, jessie, stretch distro), you will have to use the [bintray repo](https://github.com/fg2it/grafana-on-raspberry/wiki#with-apt-from-bintray-debian-repository).

# Doc
Beside install that requires rather straightforward changes, there is nothing specific about these builds. So see the [official doc](http://docs.grafana.org/installation/configuration/).

# Install
## By Hand
### From Github Release
(only for raspberry pi 2 and pi 3)
```bash 
sudo apt-get install adduser libfontconfig
curl -L https://github.com/fg2it/grafana-on-raspberry/releases/download/v4.0.1/grafana_4.0.1-1480722482_armhf.deb -o /tmp/grafana_4.0.1-1480722482_armhf.deb
sudo dpkg -i /tmp/grafana_4.0.1-1480722482_armhf.deb
```
### From Bintray
You can also download `.deb` package from the Bintray repo :
- For pi 1 : https://dl.bintray.com/fg2it/deb-rpi-1b 
- For pi 2 and pi 3 : https://dl.bintray.com/fg2it/deb

(look in `main/` and `testing`).

Once you selected the package, you can proceed as for Github release, eg:
```bash
sudo apt-get install adduser libfontconfig
curl -L https://dl.bintray.com/fg2it/deb-rpi-1b/main/g/:grafana_4.0.1-1480722218_armhf.deb -o /tmp/grafana_4.0.1-1480722218_armhf.deb
sudo dpkg -i /tmp/grafana_4.0.1-1480722218_armhf.deb
```

## With `apt` From Bintray Debian Repository
### Install some packages and add the bintray pubkey to the apt keyring
```bash
sudo apt-get install apt-transport-https curl
curl https://bintray.com/user/downloadSubjectPublicKey?username=bintray | sudo apt-key add -
```
### Update your apt source
For raspberry pi 1, use
```bash
echo "deb https://dl.bintray.com/fg2it/deb-rpi-1b jessie main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
(this repo works also for pi 2 and pi 3, but the binary could be slower than the next one)

For raspberry pi 2 and pi 3, use
```bash
echo "deb https://dl.bintray.com/fg2it/deb jessie main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
> change `jessie` for `wheezy` or `stretch` depending on your debian version

> change `main` for `testing` if you want to install beta release.

### Install
```bash
sudo apt-get update
sudo apt-get install grafana
```

> you can check available versions with `sudo apt-cache madison grafana`

# Docker
As a side product, this repo also hosts files I used to create Armhf Docker images `fg2it/grafana-armhf:<version>` which are available on [dockerhub](https://hub.docker.com/r/fg2it/grafana-armhf/).

A convenient way to get the available `<version>` from command line is:
```bash
curl -sS https://registry.hub.docker.com/v2/repositories/fg2it/grafana-armhf/tags/ | python -m json.tool | grep name
```

## Docker Container Doc
See the [Readme](https://github.com/fg2it/grafana-on-raspberry/tree/master/docker/v4.x#running-your-grafana-container). It is based on the official [doc](https://github.com/grafana/grafana-docker/tree/8e4f7054e1b1fa6eb1d0e06c7e81fc92514a98d6#running-your-grafana-container) with obvious changes.

# DIY
I try to provide extensive notes on how I built the packages. You can find them in the repo.
* For the **current stable** version, have a look at [ci](https://github.com/fg2it/grafana-on-raspberry/tree/v4.5.2/ci) directory.
* For the **last stable v3** version, have a look at [Readme.txt](https://github.com/fg2it/grafana-on-raspberry/blob/master/old-versions/wheezy-jessie/README.md) for the debian package.
* For the docker images, this is less user friendly : see the [Dockerfile](https://github.com/fg2it/grafana-on-raspberry/blob/master/docker/v4.x/Dockerfile) and related scripts in the corresponding [folder](https://github.com/fg2it/grafana-on-raspberry/tree/master/docker/v4.x).