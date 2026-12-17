# jenkins_project
creating the jenkins pipeline
step 1 - create an instance
<img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/504fd468-2b30-4e96-9b74-9a6d8b050649" />
<img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/66646531-5cf5-4b8d-9f21-338c1ab634fd" />
<img width="1917" height="1105" alt="image" src="https://github.com/user-attachments/assets/473f2ae3-88fc-4d0c-9ab7-8e2b6d3f3d78" />
<img width="1917" height="1097" alt="image" src="https://github.com/user-attachments/assets/b511a23e-0b06-4587-9a80-bf6d516f91b9" />
step - 2 connect the instance
<img width="1940" height="1086" alt="image" src="https://github.com/user-attachments/assets/22a12032-c3c5-4fec-882a-d91062d595ef" />
step -3 steps to install the jenkins
<img width="1917" height="1061" alt="image" src="https://github.com/user-attachments/assets/6bb582e5-7e33-4d65-82e4-484aa4d9562d" />
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/rpm-stable/jenkins.repo
sudo yum upgrade
# Add required dependencies for the jenkins package
sudo yum install fontconfig java-21-openjdk
sudo yum install jenkins
sudo systemctl daemon-reload
> check the java version is installed or not using command yum list java* , it will list all the java versions available
<img width="1931" height="1097" alt="image" src="https://github.com/user-attachments/assets/ef027416-901b-4b4d-9389-e5f164848206" />
<img width="1932" height="1140" alt="image" src="https://github.com/user-attachments/assets/11fa9e6a-128f-4fc4-9463-30e900769e29" />
> now run the command  yum install java-21-amazon-corretto-headless.x86_64  -y to install the java 21
<img width="965" height="250" alt="image" src="https://github.com/user-attachments/assets/5ca8a124-9342-4360-b777-77150ec9bf7b" />
<img width="1025" height="132" alt="image" src="https://github.com/user-attachments/assets/ab171f25-7842-4f14-9d06-d0161e81d36a" />
> install the MAVEN
open maven site > right click on tar file and copy the link address
> <img width="1917" height="1107" alt="image" src="https://github.com/user-attachments/assets/538bb4a3-2fb5-441b-94e0-83deca60ab49" />
> now cd into the opt directory - where we install the softwares - cd /opt - ls
<img width="478" height="97" alt="image" src="https://github.com/user-attachments/assets/5fb659f4-d508-45fb-8d6d-5b5d7cd20841" />
> install the maven using the command wget https://dlcdn.apache.org/maven/maven-3/3.10.3/binaries/apache-maven-3.10.3-bin.tar.gz
> run the ls command to view the tar file
<img width="1914" height="371" alt="image" src="https://github.com/user-attachments/assets/1c716ea1-0a9a-4b35-a331-6cd247343317" />
> now untar the file using the command tar -xvzf apache-maven-3.10.3-bin.tar.gz
<img width="875" height="117" alt="image" src="https://github.com/user-attachments/assets/1b4631ac-911d-47bb-ba38-e6cfbc8980a4" />
now run the ls command to view the untar and tar files
> now delete the tar file using the command rm apache-maven-3.10.3-bin.tar.g
<img width="811" height="202" alt="image" src="https://github.com/user-attachments/assets/025ca057-c623-4a8d-abb9-a00421a5a0b4" />
now run the ls command > you can view only the untar file now
> now rename the folder using the command  mv apache-maven-3.10.3/ maven
<img width="705" height="130" alt="image" src="https://github.com/user-attachments/assets/ef016a31-d1e6-4dde-9241-8f4a1a1bbb08" />
> cd into the maven using the command cd maven/ than ls
the maven is installed in the cd maven/
<img width="587" height="122" alt="image" src="https://github.com/user-attachments/assets/e8fc8c82-026c-4319-b099-b5c73e8f796e" />
maven is installed under the path /opt/maven
> Install the Jenkins
-clone the jenkins repository using the command
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/rpm-stable/jenkins.repo
> now run the command to install the jenkins
yum install jenkins -y
<img width="640" height="126" alt="image" src="https://github.com/user-attachments/assets/6ee25af3-7d8b-441b-8c2b-6dff7126c3b9" />
> now check the jenkins is running or not using the command
go the root user by running the command cd .. two times than run the command systemctl status jenkins > systemctl start jenkins > systemctl status jenkins
<img width="1917" height="1112" alt="image" src="https://github.com/user-attachments/assets/330722ae-6e87-4e1d-9f1c-5085852f1899" />
> install the git
yum install git -y
<img width="664" height="232" alt="image" src="https://github.com/user-attachments/assets/be093814-866d-41f5-9ef0-f0facbb24625" />
> Maven goals
<img width="1917" height="1092" alt="image" src="https://github.com/user-attachments/assets/de1d5526-34c0-46d5-952c-ab1c02bf3a9f" />
validate - validate the project is correct and all necessary information is available
compile - compile the source code of the project
test - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
package - take the compiled code and package it in its distributable format, such as a JAR.
verify - run any checks on results of integration tests to ensure quality criteria are met
install - install the package into the local repository, for use as a dependency in other projects locally
deploy - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.
<img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/64135d7d-f371-455a-b89b-911c11f1a705" />
> Fork the repo > Clone the repository - first maven project
git clone https://github.com/CloudNinjaa/first-maven-project.git
<img width="1917" height="1112" alt="image" src="https://github.com/user-attachments/assets/dac9fdfe-eb55-4b75-bfb3-64854582364a" />
<img width="1212" height="701" alt="image" src="https://github.com/user-attachments/assets/024dd9a6-ed38-42cb-9d1a-f33bf106c9cf" />
git repo is cloned now
cd into the repo > run the ls command
<img width="1031" height="772" alt="image" src="https://github.com/user-attachments/assets/18c52e40-55fc-42c7-b39f-02114c8d4596" />
> install the maven using the command
yum install maven -y than run the ls command - you can view the pom.xml and src files.
<img width="894" height="225" alt="image" src="https://github.com/user-attachments/assets/1e1e4504-8e42-4399-af33-476cddf1905b" />
now run the maven goal commands 1. mvn validate
<img width="915" height="310" alt="image" src="https://github.com/user-attachments/assets/8ca13afa-0439-4d90-9e8a-82782496b2d5" />
now run another maven goal - mvn compile - it will automatically build the source code - it will show the target file after building source code
<img width="836" height="281" alt="image" src="https://github.com/user-attachments/assets/86fd7d3d-b38a-4a8c-9846-4cc782d6e06d" />
<img width="555" height="112" alt="image" src="https://github.com/user-attachments/assets/ddc03f21-c640-45bb-a8c1-95521dcbce0b" />
now cd into the target folder - you can see the generated source code
cd target/ than run the ls command
<img width="720" height="177" alt="image" src="https://github.com/user-attachments/assets/378d75da-69f7-4293-826c-7564670c50a5" />
run the cd .. command to move to the folder first-maven-project - now run the maven goal command mvn test - if you want to run the test scripts(test cases) that you developed.
<img width="825" height="327" alt="image" src="https://github.com/user-attachments/assets/203d1ff6-3d1f-4a05-9a74-f2841b9d3b2a" />
now run the command mvn package
`mvn package` compiles your project's source code, runs its unit tests, and bundles the compiled code and resources into a distributable format—typically a `.jar`, `.war`, or `.ear` file—as specified by the `<packaging>` tag in your `pom.xml`.

The resulting file is saved in your project's `target/` directory.

### What it does under the hood

Maven's default build lifecycle is sequential, so running `mvn package` automatically executes all earlier phases in order:

1. **`validate`** — Checks that the project structure and `pom.xml` are valid.
2. **`compile`** — Compiles the source code into bytecode.
3. **`test`** — Runs unit tests against the compiled code. If any test fails, the build stops and no package is created.
4. **`package`** — Bundles the compiled code into the final archive (e.g., `my-app-1.0.jar`).

### Common variations

* **`mvn clean package`** — Deletes the `target/` directory first to ensure a fresh build without leftover files from previous builds.
* **`mvn package -DskipTests`** — Packages the application without running the unit tests (useful for quick local builds).

Unlike `mvn install`, `mvn package` only creates the file inside your project's `target/` folder—it does not copy the artifact to your local Maven repository (`~/.m2`) for other local projects to use as a dependency.
<img width="730" height="193" alt="image" src="https://github.com/user-attachments/assets/bd41e2c5-f01d-4e7f-b12e-744af53d88d4" />
now go to the root folder using cd .. > run the command rm -rf first-maven-project  to remove the project file
<img width="1272" height="150" alt="image" src="https://github.com/user-attachments/assets/45ae6ba5-a25a-4423-b2ea-190c8ca00e1a" />
now run the command to clone the repository that contains the latest code
git clone https://github.com/CloudNinjaa/first-maven-project.git
<img width="1122" height="285" alt="image" src="https://github.com/user-attachments/assets/4875cb6f-14b0-4ecc-a727-0b6090a8f630" />
now run the ls > cd into the first-maven-project/ > now run the ls command - you see the pom.xml file and src file that we cloned
<img width="1485" height="180" alt="image" src="https://github.com/user-attachments/assets/e4aa1a12-a0c2-41d8-8466-5c1b705e9cdc" />
now run the maven goals with this latest code - mvn validate
<img width="912" height="356" alt="image" src="https://github.com/user-attachments/assets/21929ecd-99b2-42be-8c38-08522c31cbd1" />
now run the another goal  mvn compile  > it will create the target folder after compilation
<img width="1086" height="481" alt="image" src="https://github.com/user-attachments/assets/4a37d285-e33b-4b23-abfe-7aa888995cc3" />
now run the ls command to view the target folder
ls
<img width="537" height="92" alt="image" src="https://github.com/user-attachments/assets/998e0d25-b176-492f-8d9d-cac0563795e5" />
now run the mvn package to package the source code 
<img width="916" height="216" alt="image" src="https://github.com/user-attachments/assets/e9891160-504e-4533-97e8-03ded070ad43" />
now run the ls command > cd into target/ > than run the ls command 
you will see the generated-sources folder that has source code and first-demo-project.war file 
jenkins will use this war file and deploy it into the server
<img width="1917" height="615" alt="image" src="https://github.com/user-attachments/assets/85b7228d-f848-442f-8008-53997e260ccd" />
first run the cd .. to move back to the first-maven-project folder > now run the maven clean command
now run the command mvn clean > this will remove the target file
<img width="1105" height="291" alt="image" src="https://github.com/user-attachments/assets/d43f0150-a188-485c-ba14-e4855e09d9fd" />
now run the ls command to verify that target folder is removed or not
ls
<img width="583" height="112" alt="image" src="https://github.com/user-attachments/assets/0199ac05-6b80-40ba-806a-90f94c767101" />

>Tomcat - server
<img width="1917" height="1100" alt="image" src="https://github.com/user-attachments/assets/08fa2876-e223-4264-8f29-cd56457af907" />
<img width="1917" height="1102" alt="image" src="https://github.com/user-attachments/assets/392a71d8-92fb-4e5b-a6d9-8eca614ac82d" />
<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/0e58d195-b5c4-4127-bf04-f17a54195aa5" />
<img width="1917" height="1081" alt="image" src="https://github.com/user-attachments/assets/a6cc98fa-21b4-4fcd-b512-76ae16cb7b2d" />
connect the instance
<img width="1917" height="1112" alt="image" src="https://github.com/user-attachments/assets/5488e5ea-5c55-488e-96c9-45c1949660eb" />
> To install the tomcat - first install the java - yum install java -y
<img width="1922" height="696" alt="image" src="https://github.com/user-attachments/assets/2aaa2d0d-8522-483a-8e0e-c9257515cb49" />
<img width="1917" height="1080" alt="image" src="https://github.com/user-attachments/assets/33e368a8-ee45-4b0b-85d2-f6f2f385043a" />
> cd into /opt than run the command wget https://downloads.apache.org/tomcat/tomcat-9/v9.0.125/bin/apache-tomcat-9.0.125.zip.sha512
<img width="1367" height="354" alt="image" src="https://github.com/user-attachments/assets/a1958f0a-801c-4d32-b0ed-7f8997eada29" />
unzip the file
<img width="784" height="157" alt="image" src="https://github.com/user-attachments/assets/58d15363-dbcf-44ca-ab86-5f1512146cc1" />
run the ls command
<img width="641" height="117" alt="image" src="https://github.com/user-attachments/assets/efa97e1a-5202-4248-83bb-72f5ccfe24c7" />
now remove the zip file using the remove command
rm apache-tomcat-9.0.125.zip  than run the ls command
<img width="739" height="195" alt="image" src="https://github.com/user-attachments/assets/f1fbdf71-8cd6-41de-8089-950457f7008c" />
rename the file using the mv command
mv apache-tomcat-9.0.125/ tomcat
<img width="720" height="133" alt="image" src="https://github.com/user-attachments/assets/09876d8a-eaf1-4873-ad83-d53279e0ee65" />
cd into the tomcat than run the pwd command
<img width="1814" height="532" alt="image" src="https://github.com/user-attachments/assets/5f5b0b78-2d3b-4443-a58d-e830bb8819ad" />
add the 8080 port to the tomcat server
<img width="1917" height="831" alt="image" src="https://github.com/user-attachments/assets/063f5e1d-a213-447b-8b3f-637802efaaac" />
copy the ip address and run in the browser with port 8080
13.232.208.183:8080
<img width="1916" height="666" alt="image" src="https://github.com/user-attachments/assets/9fa05a17-1414-411e-a85b-07dcef4d2b43" />
Now try to login into the manager app by clicking on the Manager app button
<img width="1936" height="675" alt="image" src="https://github.com/user-attachments/assets/732c1cb1-98f4-4b36-a398-0575b1431b5a" />
it is showing the status code as 403
By default the Manager is only accessible from a browser running on the same machine as Tomcat. If you wish to modify this restriction, you'll need to edit the Manager's context.xml file.
now we need to modify the context.xml file
>find the context.html file using below command
find / -name context.xml
<img width="1018" height="702" alt="image" src="https://github.com/user-attachments/assets/b736aef3-c0be-4d04-8a4f-8367c91123db" />
we need to edit these files to remove the restrictions(avoid the status code 403)
/opt/tomcat/webapps/host-manager/META-INF/context.xml
/opt/tomcat/webapps/manager/META-INF/context.xml
now vi into the /opt/tomcat/webapps/host-manager/META-INF/context.xml
<img width="997" height="286" alt="image" src="https://github.com/user-attachments/assets/afc6131b-5563-4c29-b662-f43a61345ae2" />
<img width="1916" height="1087" alt="image" src="https://github.com/user-attachments/assets/0e7effcc-b629-457b-bc1f-2d978e7a0a61" />
By default it is restricted to access to the local host - we are commenting out these lines so that we have the internet access
  <!--  <Valve className="org.apache.catalina.valves.RemoteCIDRValve"
  allow="127.0.0.0/8,::1/128" /> -->
now vi into the manager file /opt/tomcat/webapps/manager/META-INF/context.xml
<img width="1032" height="160" alt="image" src="https://github.com/user-attachments/assets/ea55738b-824c-4d67-ab03-83b732c07954" />
<img width="1917" height="1081" alt="image" src="https://github.com/user-attachments/assets/144488bd-0abc-4845-97fb-09b8173e4065" />
here also we are bypassing the local server and giving the access to the internet
 <!--  <Valve className="org.apache.catalina.valves.RemoteCIDRValve"
  allow="127.0.0.0/8,::1/128" /> --> 
<img width="960" height="152" alt="image" src="https://github.com/user-attachments/assets/58d40bea-a253-4316-893a-94f3c3a53d0d" />
now refresh the server
<img width="1907" height="730" alt="image" src="https://github.com/user-attachments/assets/4826bb0c-3622-4ff7-9b90-22a12e557c18" />
<img width="1917" height="545" alt="image" src="https://github.com/user-attachments/assets/a8b33656-ad61-4934-8f3d-9611e9a58f64" />
The error 403 is resolved - now we can able to access the manager application through the internet.
we did not set the credentials right now.
click on cancel button - you will get 401 unauthorised error
<img width="1778" height="604" alt="image" src="https://github.com/user-attachments/assets/3b39db8a-5516-475c-9a3d-1649fd19eb48" />
You are not authorized to view this page. If you have not changed any configuration files, please examine the file conf/tomcat-users.xml in your installation. That file must contain the credentials to let you use this webapp.
now edit the conf/tomcat-users.xml file and add the below script
<role rolename="manager-gui"/>
<user username="tomcat" password="tomcat" roles="manager-gui"/>
cd into the /opt/tomcat/ 
ls
cd /conf
ls
edit into the tomcat-users.xml
<img width="1492" height="283" alt="image" src="https://github.com/user-attachments/assets/253e236d-770c-49ed-8c74-4ac2bf1c6e93" />
vi tomcat-users.xml
<img width="627" height="92" alt="image" src="https://github.com/user-attachments/assets/07753be1-af3c-4e0c-8b2c-d721b94179b9" />
<img width="1938" height="1085" alt="image" src="https://github.com/user-attachments/assets/62e1865f-18c0-493e-a30b-2ab7f773e5c9" />
now access the manager app with username tomcat and password tomcat
<img width="1547" height="432" alt="image" src="https://github.com/user-attachments/assets/d4c6afa8-78d2-4377-8e8c-8e12d68961cd" />
<img width="1917" height="1090" alt="image" src="https://github.com/user-attachments/assets/56cc990e-b6d2-40ac-abd4-af2366665c39" />
now let us create the another user with the name admin and password as admin
<img width="1933" height="1072" alt="image" src="https://github.com/user-attachments/assets/33b41384-9594-44c6-9f0c-f15367cbb6e7" />
<img width="1917" height="1101" alt="image" src="https://github.com/user-attachments/assets/a0d76397-1909-4fe8-adf5-3f8c03be4380" />

start the jenkins project and tomcat also
tomcat
<img width="1928" height="1085" alt="image" src="https://github.com/user-attachments/assets/34b0527f-4e06-4aeb-aae9-c2c491c35428" />
jenkins
<img width="1917" height="1066" alt="image" src="https://github.com/user-attachments/assets/3b9a1b45-311b-4aa2-93fe-9a8d28b25534" />
<img width="1917" height="1105" alt="image" src="https://github.com/user-attachments/assets/b460236c-51bc-41a8-aac0-db049f30612a" />


