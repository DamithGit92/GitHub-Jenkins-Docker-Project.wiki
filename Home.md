# 01. GitHub Jenkins Docker Pipeline - Project
*Welcome to the GitHub-Jenkins-Docker-Project wiki!*

***

**Launch 2 ec2 instances**

> Here I'm launching 2 AWS ubuntu ec2 instances
- One for Jenkins-server
- Other one for Web-Server

**Install Docker on both servers**

	sudo su -
	sudo apt update -y
	sudo apt install openjdk-11-jre -y 
	java -version
	sudo apt install docker.io -y 
	usermod -aG docker ubuntu
	systemctl restart docker
	systemctl status docker
	systemctl start docker
	systemctl enable docker

**Install & configuration Jenkins on Jenkins-server**
	
	curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee \
	/usr/share/keyrings/jenkins-keyring.asc > /dev/null
	echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
	https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
	/etc/apt/sources.list.d/jenkins.list > /dev/null
	sudo apt-get update -y
	sudo apt-get install jenkins -y
	usermod -aG docker ubuntu
	systemctl status jenkins
	systemctl start docker
	systemctl enable docker
	
> Enable _All-traffic_ in _anywhere_

![](https://github.com/DamithGit92/GitHub-Jenkins-Docker-Project/blob/main/Pipeline/.Wiki/inbound-rule.JPG)

- > Run Jenkins server Public IPv4 address on a browser with port 8080 

**Create a pipeline and define the stages**

> git checkout

> Docker build image

> pushing images to docerHub

> Docker container deployment

- > Run web server Public IPv4 address on a browser with port 9000 

***

Here I'm using https://github.com/startbootstrap/startbootstrap-sb-admin/archive/gh-pages.zip sample bootstrap template. 

***

Enjoy !!!