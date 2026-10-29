# Setting up a home directory website page:

1. First we are going to create a directory on the server to be our home directory:
```
mkdir -y ~/VelaSupport/html 
cd ~/VelaSupport 
```

2. Next, we are going to create a basic test page for our website:
```
nano html/index.html
```

3. Paste a basic script to start off your website:
```
<html>
<head>
<title>
VelaSupport
</title>
</head>
<body>
Hello from the first official VelaSupport page!
</body>
</html>
```

# Installing Docker Engine
* To install Docker there are two separate options that we could choose from

## Install using the `apt` repository:
1. Set up Docker's `apt` repository.
```
# Add Docker's official GPG key:
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
```

2. Install the Docker packages:
```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

   * After installation, verify that Docker is running:
```
 sudo systemctl status docker
```

   * If Docker is not running, start it manually:
```
 sudo systemctl start docker
```

3. Verify that the installation is successful by running the `hello-world` image:
```
 sudo docker run hello-world
```


## Install from a package: 

1. Go to https://download.docker.com/linux/ubuntu/dists/.

2. Select your Ubuntu version in the list.

3. Go to `pool/stable/` and select the applicable architecture (`amd64`, `armhf`, `arm64`, or `s390x`).

4. Download the following `deb` files for the Docker Engine, CLI, containerd, and Docker Compose packages:

   * `containerd.io_<version>_<arch>.deb`
   * `docker-ce_<version>_<arch>.deb`
   * `docker-ce-cli_<version>_<arch>.deb`
   * `docker-buildx-plugin_<version>_<arch>.deb`
   * `docker-compose-plugin_<version>_<arch>.deb`

5. Install the `.deb` packages. Update the paths in the following example to where you downloaded the Docker packages.
```
 sudo dpkg -i ./containerd.io_<version>_<arch>.deb \
  ./docker-ce_<version>_<arch>.deb \
  ./docker-ce-cli_<version>_<arch>.deb \
  ./docker-buildx-plugin_<version>_<arch>.deb \
  ./docker-compose-plugin_<version>_<arch>.deb
```

   * After installation, verify that Docker is running:
```
 sudo systemctl status docker
```

   * If Docker is not running, start it manually:
```
 sudo systemctl start docker
```

6. Verify that the installation is successful by running the hello-world image:
```
 sudo docker run hello-world
```


# Resources: 
* [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/#installation-methods)









