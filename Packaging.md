This page is about how to make the Debian package (.deb) file.  It is mainly just a note to myself (David Grayson).

## Good resources

* https://wiki.debian.org/IntroDebianPackaging
* https://wiki.debian.org/HowToPackageForDebian

## Prerequisites

```
sudo apt-get install build-essential devscripts debhelper
```

## Build the package

```
wget https://github.com/DavidEGrayson/minimu9-ahrs/archive/2.0.0.tar.gz
mv 2.0.0.tar.gz minimu9-ahrs_2.0.0.orig.tar.gz
tar -xzvf minimu9-ahrs_2.0.0.orig.tar.gz
cd minimu9-ahrs-2.0.0
cp -R (debian directory from last release) into here
cp LICENSE.txt debian/copyright
export DEBFULLNAME="David Grayson"
export DEBEMAIL="davidegrayson@gmail.com"
dch -d --no-auto-nmu  # Enter changelog info
# Update any other Debian files that might need to be changed.
debuild -us -uc
```

## Test it

```
cd ..
sudo dpkg --install minimu9-ahrs_2.0.0-1_armhf.deb
dpkg -L minimu9-ahrs
```

## Upload it

```
scp minimu9-ahrs_2.0.0* davidegrayson:minimu9-ahrs/debian/
```

This makes it available at http://www.davidegrayson.com/minimu9-ahrs/debian/.