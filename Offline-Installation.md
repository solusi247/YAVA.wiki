# Assumption

* OS yang digunakan CentOS 7.x x86_64 atau **el7** family yang lain(Redhat, CentOS, OracleLinux, _etc_). Untuk OS yang lain silahkan disesuaikan.
* Menggunakan 3 node:
  * yava00.solusi247.com (Master)
  * yava01.solusi247.com (Worker)
  * yava02.solusi247.com (Worker)

# Prerequisite

* CentOS ISO Everything (~ 7 GB)
* YAVA local repo (YAVA, YAVA_UTILS, ambari)

  [[images/yava-repo.png]]

# Preparation

* Password-less SSH

  ```
[root@yava00 ~]# ssh-keygen -t rsa 
[root@yava00 ~]# ssh-copy-id -i .ssh/id_rsa.pub root@ip-yava00
[root@yava00 ~]# ssh-copy-id -i .ssh/id_rsa.pub root@ip-yava01
[root@yava00 ~]# ssh-copy-id -i .ssh/id_rsa.pub root@ip-yava02
  ```

  Cek apakah sudah bisa autologin.

* Setting DNS
  - Untuk small cluster bisa langsung edit `/etc/hosts`

    ```
[root@yava00 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

#IP             FQDN            Alias
10.1.80.160     yava00.solusi247.com    yava00
10.1.80.161     yava01.solusi247.com    yava01
10.1.80.162     yava02.solusi247.com    yava02
    ```

    Copy ke semua node
    ```
[root@yava00 ~]# for i in `cat all-nodes.txt`; do rsync -avz /etc/hosts root@${i}:/etc/hosts; done
    ```

    Cek baik forward maupun reverse
    ```
[root@yava00 ~]# getent hosts yava01
10.1.80.161     yava01.solusi247.com yava01
[root@yava00 ~]# getent hosts 10.1.80.162
10.1.80.162     yava02.solusi247.com yava02
[root@yava00 ~]# getent hosts yava00.solusi247.com
10.1.80.160     yava00.solusi247.com yava00
    ```

  - Untuk large cluster harus menggunakan DNS server seperti `BIND` atau `dnsmasq`
* Enable NSCD
* Configure CentOS local repo
* Install JDK
* Setting `ulimit`
* Disable SELINUX
* Disable iptables
* Disable ipv6
* Enable NSCD
* Enable NTP

# Installation