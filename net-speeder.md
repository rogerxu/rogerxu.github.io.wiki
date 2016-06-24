[net-speeder](https://github.com/snooda/net-speeder)

## yum

Fix `yum` repository

```sh
$ cd /etc/yum.repos.d/
$ ls
CentOS-Base.repo
$ vim CentOS-Base.repo
remark out baseurl
```

```sh
$ yum install -y deltarpm
```

## Python

Upgrade python

```sh
$ yum update -y python
$ python --version
```

## pip

Install `pip`

```sh
$ wget https://bootstrap.pypa.io/get-pip.py
$ python get-pip.py
$ pip --version
```

## Shadowsocks

Install `shadowsocks`

```sh
$ pip install shadowsocks
```

[Configuration via Config File](https://github.com/shadowsocks/shadowsocks/wiki/Configuration-via-Config-File)

Create a config file `/etc/shadowsocks.json`. Example:

```json
{
    "server": "0.0.0.0",
    "server_port": 443,
    "local_address": "127.0.0.1",
    "local_port": 1080,
    "password": "mypassword",
    "timeout": 300,
    "method": "rc4-md5",
    "fast_open": false
}
```

To run in the foreground:

```sh
$ ssserver -c /etc/shadowsocks.json
```

To run in the background:

```sh
$ ssserver -c /etc/shadowsocks.json -d start
$ ssserver -c /etc/shadowsocks.json -d stop
```

## Speedtest

Install speedtest

```sh
$ pip install speedtest-cli
$ speedtest --list | grep -i 'shanghai'
5083) Shanghai Branch, China Unicom (Shanghai, China)
```

Test network speed

```sh
$ speedtest --server=5083
```

## EPEL

epel: https://fedoraproject.org/wiki/EPEL/zh-cn

Install epel

```sh
$ yum install epel-release
```

Install dependencies

```sh
$ yum install libnet libpcap libnet-devel libpcap-devel
```

## net-speeder

```sh
$ wget https://github.com/snooda/net-speeder/archive/master.zip
$ unzip master.zip
```

### Build

Build with Linux Cooked interface (venetX, OpenVZ):

```sh
$ sh build.sh -DCOOKED
```

Build with standard interface (Xen, KVM, physical machine)

```sh
$ sh build.sh
```

```sh
$ cp net_speeder /usr/bin
```

### Run

Run

```sh
$ net_speeder venet0 "ip"
```

Add to boot script

```sh
$ echo 'nohup net_speeder venet0 "ip host `hostname -i` and src port 443" >/dev/null 2>&1 &' >> /etc/rc.d/rc.local
```

`/etc/rc.d/rc.local`

```sh
nohup net_speeder venet0 "ip host `hostname -i` and src port 443" >/dev/null 2>&1 &
```