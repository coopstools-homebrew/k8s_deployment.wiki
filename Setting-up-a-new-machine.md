This repo is meant to be deployed to any k8s instance, including both homebrew and cloud based. For homebrew, these are the steps used to initialize a new machine.

## K8S Controller

Load ubuntu 20 onto new machine.

### New Machine initial setup

`sudo apt update`

`sudo apt install net-tools vi openssh-server`

Verify with `sudo systemctl status ssh`

Open up the firewall with `sudo ufw allow ssh`

`mkdir ~/.ssh`

At this point, you will want to add your public key to the ~/.ssh/authorized_keys at this point. It's your choice of how to copy it over. I use scp with `scp ~/.ssh/coopstools.pub coopstools@coopstools-sf-core-box:~/.ssh/authorized_keys`

Verify the hostname, at `/etc/hostname` is set to a value you want to use.

Then finally, we are going to disable password login with the following command
`sed -i "s/#PasswordAuthentication yes/PasswordAuthentication no/g" /etc/ssh/sshd_config`

We are now done with working on the k8s controller machine. From here on, we can work through ssh (or better yet, ansible).

### On dev machine

I recommend updating your ssh config with the hostname of the controller machine. I'm adding an entry like this:
```
HOST k8sctrl
  HostName coopstools-sf-core-box
  User coopstools
  IdentityFile ~/.ssh/coopstools
```
Now, we should be able to ssh into our machine

## K8S Node