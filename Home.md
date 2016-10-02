#  Installation

## Centos 7
> -  yum -y update
> - yum -y install git zlib-devel openssl-devel make autoconf automake gcc
> - git clone -b V_7_2 https://github.com/VerneGlobal/openssh-portable.git
> - cd openssh-portable
> - adduser sshd
> - autoheader ; autoconf
> - ./configure --prefix=$HOME/ssh-verne-hpn; make; make install

## Ubuntu 14.04

> - sudo apt-get update
> - sudo apt-get install -y git zlib1g-dev libssl-dev make autoconf automake gcc
> - git clone -b V_7_2 https://github.com/VerneGlobal/openssh-portable.git
> - cd openssh-portable
> - sudo mkdir /var/empty
> - autoheader ; autoconf
> - ./configure --prefix=$HOME/ssh-verne-hpn; make; make install

# Tune TCP
- Add the following to /etc/sysctl.conf

```
net.ipv4.tcp_window_scaling = 1
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096        16384   16777216
```

- `sudo sysctl -p /etc/sysctl.conf`

# Running
###  sshd
- `$HOME/ssh-verne-hpn/sbin/sshd -o Port=2222 -o -D`

###  scp
- HPN ssh will autotune the connection (-o TCPRcvBufPoll=yes is the default)
 - `$HOME/ssh-verne-hpn/bin/scp  -o Port=2222`

- Explicit buffer size
 - `$HOME/ssh-verne-hpn/bin/scp  -o Port=2222 -o TCPRcvBufPoll=no -o HPNBufferSize=16M -o TCPRcvBuf=16M`