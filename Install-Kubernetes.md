1) Install Docker on ALL machines


Reference:
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

```sudo apt update;sudo apt install apt-transport-https ca-certificates curl software-properties-common -y```

```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -```
```sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"```



```apt-cache policy docker-ce```

```sudo apt install docker-ce -y```

```sudo systemctl status docker```

* Execute docker without sudo for the user you will be connected to & run Docker

-- Login to the <user>

```sudo usermod -aG docker ${USER}```

**<Logout & Login back>**

groups

* Add other users if any from which you would access Docker

```sudo usermod -aG docker <username>```



