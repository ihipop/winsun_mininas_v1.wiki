# Install `sudo`

`sudo` is required for the build script. It is also recommended to use `sudo` other than `su` to fulfill privileged tasks.

```
# su
# apt-get install sudo
# adduser <username> sudo
```

restart the system

# Install other tools

```
# remove CD-ROM in apt source file.
sudo nano /etc/apt/sources.list

# install git and vim
sudo apt-get -y install git vim xclip chromium-browser
```

# Configure git and github

```
ssh-keygen -t rsa -b 4096 -C “you@youremail.com"
...
...
xclip -sel clip < ~/.ssh/id_rsa.pub
```

Paste ssh key to your github account.

Test your ssh key set up.

```
ssh -T git@github.com
```



