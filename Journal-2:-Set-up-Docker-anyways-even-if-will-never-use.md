## Table of Contents

[Objective](#Objective)

[Progress](#Progress)

[Conclusion](#Conclusion)

## Objective:

EST time required: 2h
Start date: 2020-01-10

Install Docker into my Ubuntu virtual machine so I have VMs running inside VMs.

Setup the provided BCB420 dockerfile.

Load in my BCB410 package as well.

End up using RStudio for everything like in BCB410.

## Progress:

* Followed steps detailed in https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository
to get docker. Just copied and pasted from their documentation.

* Potential complication: 
when running following subcommand:
```
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```
I get the following error message:
```
E: The repository 'https://download.docker.com/linux/ubuntu eoan Release' does not have a Release file.
N: Updating from such a repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) manpage for repository creation and user configuration details.
```
Proceeding anyway and seeing if I can install from the docker repository anyways.
* It didn't work. Official workaround is to use 'disco' (19.04) instead of 'eoan' (19.10) binaries, although stability is not guaranteed.

Now I need to remove the eoan repository or get the error message every time I apt-get update.
Manually navigated to /etc/apt and removed the line in sources.list using sudo nano.

This worked and I was able to install from the added disco repository:

``` 
sudo apt-get install docker-ce docker-ce-cli containerd.io
```
This is apparently not the latest and greatest docker, but likely good enough for our purposes.

* Now, grabbing the dockerfile from a clone of general course repo and trying to build image.

* Didn't work, got error message which I googled. After running following command in post installation steps issue was resolved.
```
sudo usermod -aG docker $USER
```

* docker run hello-world works now.
```
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
```

* now trying to build our dockerfile.
* As expected, this will take forever and eat all of my bandwidth, but it seems to be working.
Will update further when this is done.

* Actually, for our intents and purposes the amount of work that would be considered necessary for class is done here. Running the container is trivial.

Time used: 2h+ of waiting for R to install AGAIN inside a VM inside my VM End date: 2020-01-10

Any further updates is just for fun.

## Conclusion:

* Docker was as bad of an idea as I thought it was.
    * Not updated for 19.10 ubuntu: need hacks
    * Overhead incurred and bandwidth costs ridiculous when I could just leverage my existing RStudio install