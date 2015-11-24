### useful links
* https://wiki.transmartfoundation.org/display/transmartwiki/Install+the+current+official+release

### installation notes
* $ wget https://github.com/tranSMART-Foundation/transmart-data/archive/release-1.2.4.zip

* $ sudo apt-get update
* $ sudo apt-get install p7zip-rar p7zip-full unace unrar zip
* $ sudo apt-get install unzip

* $ unzip release-1.2.4.zip

* $ sudo apt-get install make

* $ sudo make -C env ubuntu_deps_root

* $ sudo make -C env ubuntu_deps_regular

* $sudo apt-get install -y ant

* $sudo apt-get install -y maven

* $sudo apt-get install -y vim

#### install Grails 2.x

* curl -s get.sdkman.io | bash
* source "$HOME/.sdkman/bin/sdkman-init.sh"
* sdk install grails 2.3.11
* sdk install groovy 2.4.5

#### install Tomcat 7.0
* sudo apt-get install -y tomcat7

#### Install R and Rserve
* cd ~/transmart/transmart-data
* . ./vars
* make -C R install_packages