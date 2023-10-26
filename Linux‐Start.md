## Proxy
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