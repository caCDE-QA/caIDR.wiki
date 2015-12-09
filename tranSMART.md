### useful links
* https://wiki.transmartfoundation.org/display/transmartwiki/Install+the+current+official+release

### installation notes

#### check ubuntu version
* lsb_release -a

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
* NOTE: There is a problem that occurs when the tranSMART webapp runs in tomcat7 (as it is, initially, installed), the application causes Tomcat to run out of Java Heap Space. The work-around, for now, is to edit the file that sets the default parameters for tomcat. Use an editor, with sudo, to edit the file /etc/default/tomcat7. Find the line that set the JAVA_OPTS system variable and change it to read:
  * JAVA_OPTS="-Djava.awt.headless=true -Xms512m -Xmx1024m -XX:+UseConcMarkSweepGC"


#### Install R and Rserve
* cd ~/transmart/transmart-data
* . ./vars
* make -C R install_packages

*  cd ~
* $ echo "export PATH=${HOME}/transmart/transmart-data/R/root/bin:$PATH" > Rpath.sh
* $ sudo mv Rpath.sh /etc/profile.d/
* $ source /etc/profile.d/Rpath.sh
* ~$ R --version

#### Install SOLR
* cd ~/transmart/transmart-data
* . ./vars
* make -C solr start

#### The tranSMART Web Application

##### Setting up a new database and sample data
* cd ~/transmart/transmart-data
* . ./vars
* make -j4 postgres
* make update_datasets
* make -C samples/postgres load_clinical_GSE8581
* make -C samples/postgres load_ref_annotation_GSE8581
* make -C samples/postgres load_expression_GSE8581

##### Create the tranSMART Configuration Files
* cd ~/transmart/transmart-data
* . ./vars
* make -C config install

##### Copy configuration files
* $ sudo mkdir /usr/share/tomcat7/.grails/
* $ sudo mkdir /usr/share/tomcat7/.grails/transmartConfig/
* $ sudo cp /home/gjiang/.grails/transmartConfig/*.groovy /usr/share/tomcat7/.grails/transmartConfig/
* $ sudo service tomcat7 restart

#### open port number 8080
* sudo iptables -I INPUT 1 -i eth0 -p tcp --dport 8080 -j ACCEPT


#### install Java JDK 7
* sudo apt-get install python-software-properties
* sudo add-apt-repository ppa:webupd8team/java
* sudo apt-get update
* sudo apt-get install oracle-java7-installer
* https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get

#### Sanity Checklist - Install OK?
* https://wiki.transmartfoundation.org/pages/viewpage.action?pageId=9536038

#### Pentaho data integration
* wget 'http://sourceforge.net/projects/pentaho/files/Data%20Integration/6.0/pdi-ce-6.0.0.0-353.zip/download'

#### RInterface
* apt-get install libxml2-dev
* apt-get install libcurl4-openssl-dev
* apt-get install libssl-dev
* sudo apt-get install libtool 
* https://github.com/google/protobuf
* export LD_LIBRARY_PATH=/usr/local/lib
* https://github.com/tranSMART-Foundation/RInterface/tree/release-1.2.5

#### Useful Links
* https://github.com/thehyve/transmart-batch/tree/master/src/main/groovy/org/transmartproject/batch/i2b2