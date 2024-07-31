### New User
Password: ` makepasswd --crypt --clearfrom passwd.txt `

``` bash
USER=test
ID_PUB="ssh-ed25519 AAAAC3NzaC1lZDI1Nddd5AAAAINFdgFkjOgbopHzasaszU2Qc5jKOstgJ"
PASSWD="i10Ods3ucA" #makepasswd --crypt --clearfrom passwd.txt
useradd -m $USER -p $PASSWD --shell /bin/bash
# Redhat: wheel,admin 
usermod -aG wheel,admin $USER
# Ubuntu: sudo,adm
usermod -aG sudo,adm $USER
mkdir /home/$USER/.ssh/
echo $ID_PUB > /home/$USER/.ssh/authorized_keys
chown -R $USER:$USER /home/$USER/.ssh
chmod 700 /home/$USER/.ssh
chmod 600 /home/$USER/.ssh/authorized_keys

```

### Proxy
```
proxy="http://proxy:3128"
echo "export http_proxy=$proxy" >> ~/.bashrc
echo "export https_proxy=$proxy" >> ~/.bashrc
echo "export http_proxy=$proxy" >> ~/.profile
echo "export https_proxy=$proxy" >> ~/.profile
export http_proxy=$proxy
export https_proxy=$proxy
```

Глобально
```
proxy="http://proxy:3128"
echo "http_proxy=$proxy" >> /etc/environment
echo "https_proxy=$proxy" >> /etc/environment

```

В RedHat  
`echo "proxy=$proxy" >> /etc/yum.conf`

В Ubuntu
```
nano /etc/apt/apt.conf.d/proxy.conf
Acquire {
  HTTP::proxy "http://proxy:3128";
  HTTPS::proxy "http://proxy:3128";
}
```