### Deployment overview

Social-Connection uses Maven and Gradle build tools. For Dev task, it uses Maven and for running FT and UAT test cases, it uses Gradle.

### <b> Deploying and running test cases (No Dev Ops). </b>

Prerequisite

* Install Java 8
* Install Maven 3.1
* Install Gradle 2+ or use Gradlew

Steps to deploy and run

* Git clone the source code at some place on your system, say its 'ROOT'
* CD to 'ROOT' and run command  `'mvn clean install tomcat7:run'`. It will download all the dependencies, run JUnit test cases and starts up tomcat server.
* For running FT and UAT test cases run command` gradle build` at 'ROOT'.(Server should be up at localhost:8080)

For checking REST web services, issue below GET request

`Add accept header as Accept = application/json or application/xml`

<b>Get All Persons</b>

> http://localhost:8080/socialconnection/api/social/1.0/person

<b>Get Path between Persons</b>

`http://localhost:8080/socialconnection/api/social/1.0/person?fromName=Foo&toName=Tim`

<b>Get Path Count between Persons</b>

> http://localhost:8080/socialconnection/api/social/1.0/person/count?fromName=Foo&toName=Tim

### <b> Deploying and running test cases using Vagrant </b>

Prerequisite

* Download VirtualBox
* Download Vagrant

Steps to start virtual VM and running test cases

* CD to `'ROOT'/test/uat `(folder contains vagrantfile and script.sh)
* Run `vagrant up`. It will download a box from [hashicorp](https://atlas.hashicorp.com/cbumgard/boxes/java). This will take a while, go and have coffee!!

* After some time, It will start a VM and service is available at `192.168.11.11:8080`

* CD to 'ROOT'/test/uat and run `gradle -Drest.baseurl=192.168.11.11:8080 build`

Vagrant file 


`Vagrant.configure(2) do |config|`
   
    `config.vm.box = "cbumgard/java"`
    `config.vm.network "private_network", ip: "192.168.11.11"`
    `config.vm.provision :shell, path: "script.sh"`
  
`end`

script.sh

`apt-get -y -q upgrade`

`apt-get -y -q install maven`

`rm -f -r ~/socialconnection`

`mkdir ~/socialconnection`

`cd ~/socialconnection`

`git clone https://github.com/pulkitmehra/socialconnection.git`

`cd ~/socialconnection`

`mvn -DskipTests=true install tomcat7:run`


