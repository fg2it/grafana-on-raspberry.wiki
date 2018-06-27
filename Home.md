---

## **Warning Notice: End of Life**

Starting from [v5.2.0-beta1](https://github.com/grafana/grafana/releases/tag/v5.2.0-beta1) Grafana introduced [official support](https://grafana.com/grafana/download/5.2.0-beta1?platform=arm) for armv7 and arm64 linux platforms. Many thanks to them for that.

As a consequence, this repo is no more needed and stops support starting from v5.2.0-beta1.

If you are using unofficial builds from this repo, you are invited to upgrade to official builds.

> Should you need armv6 build, you are invited to ask official support.

---

# What
This repo intends to provide [Grafana](http://grafana.org/) deb packages for Raspberry Pi and arm64. These packages are **unofficial** builds, made with as few modifications as possible from the original Grafana [repo](https://github.com/grafana/grafana). In fact, last builds are made with no modification at all.

# State: End of Life
**The last supported version is v5.1.4. From v5.2.0, you should use official release for arm/arm64.**

For **raspberry pi 2 and 3** (wheezy, jessie and stretch distro), you can use 
- last release [v5.1.4 release](https://github.com/fg2it/grafana-on-raspberry/releases/latest)
- last stable [v4 release](https://github.com/fg2it/grafana-on-raspberry/releases/tag/v4.6.3)
- last stable [v3 release](https://github.com/fg2it/grafana-on-raspberry/releases/tag/v3.1.1-wheezy-jessie).

For **raspberry pi 1** (wheezy, jessie, stretch distro), you will have to use the [bintray repo](https://github.com/fg2it/grafana-on-raspberry/wiki#with-apt-from-bintray-debian-repository).

For **arm64** (jessie, stretch), you can use
- last release [v5.1.4 release](https://github.com/fg2it/grafana-on-raspberry/releases/latest)

# Doc
Beside install that requires rather straightforward changes, there is nothing specific about these builds. So see the [official doc](http://docs.grafana.org/installation/configuration/).

# Install
## By Hand
### From Github Release
(only for raspberry pi 2/pi 3 and arm64)
```bash 
sudo apt-get install adduser libfontconfig
curl -LO https://github.com/fg2it/grafana-on-raspberry/releases/download/v5.0.3/grafana_5.0.3_armhf.deb
sudo dpkg -i grafana_5.0.3_armhf.deb
```
(For arm64, change armhf by arm64)

### From Bintray
You can also download `.deb` package from the Bintray repo :
- For pi 1 : https://dl.bintray.com/fg2it/deb-rpi-1b 
- For pi 2 and pi 3 : https://dl.bintray.com/fg2it/deb
- For arm64 : https://dl.bintray.com/fg2it/deb-arm64

(look in `main/`, `testing/` or `experimental`).

Once you selected the package, you can proceed as for Github release, eg:
```bash
sudo apt-get install adduser libfontconfig
curl -L https://bintray.com/fg2it/deb-rpi-1b/download_file?file_path=main%2Fg%2Fgrafana_5.0.3_armhf.deb -o /tmp/grafana_5.0.3_armhf.deb
sudo dpkg -i /tmp/grafana_5.0.3_armhf.deb
```

## With `apt` From Bintray Debian Repository
### Install some packages and add the bintray pubkey to the apt keyring
```bash
sudo apt-get install apt-transport-https curl
curl https://bintray.com/user/downloadSubjectPublicKey?username=bintray | sudo apt-key add -
```
### Step 1:  Update your apt source
(To do only once)
#### For raspberry pi 1
use
```bash
echo "deb https://dl.bintray.com/fg2it/deb-rpi-1b jessie main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
(this repo works also for pi 2 and pi 3, but the binary could be slower than the next one)

#### For raspberry pi 2 and pi 3
use
```bash
echo "deb https://dl.bintray.com/fg2it/deb jessie main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
> For all rasberry pi
> - change `jessie` for `wheezy` or `stretch` depending on your debian version
> - change `main` for `testing` if you want to install beta release.

#### For arm64
use
```bash
echo "deb https://bintray.com/fg2it/deb-arm64/grafana-on-raspberry/ stretch main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
> you can also use `jessie` instead of `stretch`.
> Prior to v5.1.0, arm64 packages were only available in "experimental". From v5.1.0, packages are in `main` or `testing` (for beta).

### Step 2: Install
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
See the [Readme](https://github.com/fg2it/grafana-on-raspberry/tree/master/docker/v4.x#running-your-grafana-container). It is based on the official [doc](https://github.com/grafana/grafana-docker/tree/8e4f7054e1b1fa6eb1d0e06c7e81fc92514a98d6#running-your-grafana-container) with straightforward changes.

# DIY
I try to provide extensive notes on how I built the packages. You can find them in the repo.
* For the **last stable** version, have a look at [ci](https://github.com/fg2it/grafana-on-raspberry/tree/v5.1.0/ci) directory.
* For the **last stable v4** version, have a look at [ci](https://github.com/fg2it/grafana-on-raspberry/tree/v4.6.3/ci) directory.
* For the **last stable v3** version, have a look at [Readme.txt](https://github.com/fg2it/grafana-on-raspberry/blob/master/old-versions/wheezy-jessie/README.md) for the debian package.
* For the docker images, this is less user friendly : see the [Dockerfile](https://github.com/fg2it/grafana-on-raspberry/blob/master/docker/v4.x/Dockerfile) and related scripts in the corresponding [folder](https://github.com/fg2it/grafana-on-raspberry/tree/master/docker/v4.x).