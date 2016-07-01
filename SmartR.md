#### Links
* https://github.com/transmart/SmartR/blob/master/README.md#installation
* https://github.com/transmart/transmartApp/blob/master/.travis.BuildConfig.groovy
* https://groups.google.com/forum/#!searchin/transmart-discuss/transmartApp/transmart-discuss/ggaJT6NlLvI/1874F__wuHIJ

#### Notes

```xml

Installation
tranSMART 16.2, eTRIKS v3 and younger builds

SmartR will be included by default. No modification necessary.
tranSMART 1.2.5 and 16.1

    Add runtime ':smart-r:1.0.RC1-SNAPSHOT' to BuildConfig.groovy in the transmartApp source code.
    Compile a WAR file via grails war for deployment.



transmartApp is the Grails application from which you can build the
final war. It uses several plugins that are in other repositories. But
if you don't want to change these, you can fetch them from nexus. Almost
you have to run is "grails war". For instance, this sequence worked for me:

$ sudo lxc-create -n test -t ubuntu # creates trusty container
$ sudo lxc-start -n test
ubuntu@test:~$ sudo apt update
ubuntu@test:~$ sudo apt install openjdk-7-jdk git curl unzip
ubuntu@test:~$ export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64
ubuntu@test:~$ source <(curl https://gist.githubusercontent.com/cataphract/9145802/raw/628b627774077bd3c0acb236914d273d5b04db9b/grails_auto)
# for auto-download of correct grails version
ubuntu@test:~$ git clone https://github.com/transmart/transmartApp.git && cd transmartApp
# need to tell grails to find artifacts in thehyve's repos
ubuntu@test:~/transmartApp$ mkdir -p ~/.grails/transmartConfig && cp .travis.BuildConfig.groovy ~/.grails/transmartConfig/BuildConfig.groovy
ubuntu@test:~/transmartApp$ grails refresh-dependencies
ubuntu@test:~/transmartApp$ grails war

```

