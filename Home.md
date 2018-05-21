Welcome to the ubuntu_setup wiki!

Some useful link -
1. How to make mac keyboard work with Ubuntu - https://ludditeirony.wordpress.com/2010/08/10/using-the-apple-aluminium-keyboard-in-fedora-linux/

How to install Python 3.6 on Ubuntu -  
sudo add-apt-repository ppa:jonathonf/python-3.6  
sudo apt-get update  
sudo apt-get install python3.6

Link - http://ubuntuhandbook.org/index.php/2017/07/install-python-3-6-1-in-ubuntu-16-04-lts/

Bash-it theme -  
https://github.com/Bash-it/bash-it#themes

How to install Albert spotlight (set ctrl + space as default) -  
sudo add-apt-repository ppa:noobslab/macbuntu  
sudo apt-get update  
sudo apt-get install albert

Link - http://www.linuxandubuntu.com/home/macbuntu-transform-ubuntu-1604-to-mac-os-x

Autostart Albert spotlight -  
cp /usr/share/applications/albert.desktop ~/.config/autostart/ && chmod +x ~/.config/autostart/albert.desktop

Link - https://github.com/albertlauncher/albert/issues/11

Install Unity Tweak Tool -  
sudo apt-get install unity-tweak-tool

Make WiFi work on Ubuntu -  
https://www.youtube.com/watch?v=muRPxhXCIRQ

Chrome -  
Download Chrome from their own page, not terminal

Install pip3 -  
sudo apt-get -y install python3-pip  

Virtualenv -  
pip3 install virtualenv  
virtualenv -p python3.6 inlaffe

Nodejs -  
https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
Do exactly like the link. Just copy paste.

Install Java -  
sudo apt install oracle-java8-installer  

Link - https://websiteforstudents.com/how-to-install-oracle-java-jdk8-on-ubuntu-16-04-17-10-18-04-desktops/

Android Studio -
Download  
Unzip in /opt  
run .studio.sh in bin
For KVM step, https://developer.android.com/studio/run/emulator-acceleration?utm_source=android-studio#vm-linux

Link - https://askubuntu.com/questions/634082/how-to-install-android-studio-on-ubuntu

React Native (on Android) -
Link - https://facebook.github.io/react-native/docs/running-on-device.html

React Native (on Ubuntu) -
Follow the installation guide from FB.  
Before running the App:  
$sudo apt-get install libc6:i386 libncurses5:i386 libstdc++6:i386 lib32z1 libbz2-1.0:i386

After running the app -
adb reverse tcp:8081 tcp:8081

Link - https://stackoverflow.com/questions/41181412/unable-to-build-react-native-2-project-to-phone


Install docker -  
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04


