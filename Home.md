Welcome to the huacho wiki!

`The nodev mount option specifies that the filesystem cannot contain special devices: This is a security precaution. You don't want a user world-accessible filesystem like this to have the potential for the creation of character devices or access to random device hardware.`



`noexec Do not allow execution of any binaries on the mounted`
`file system. This option might be useful for a server`
`that has file systems containing binaries for architec-`
`tures other than its own.`

`The nosuid mount option specifies that the filesystem cannot contain set userid files. Preventing setuid binaries on a world-writable filesystem makes sense because there's a risk of root escalation or other awfulness there.`

$ lsmod
$ lspci

$ man signal

# Using the find command
$ find /tmp -name core -type f -print
$ find /var/log/ -name "*.log" -type f -print
$ find /etc -name "http*" -type f

# Using the rpm command
$ man rpm
$ rpm -?
$ rpm --usage
$ rpm -q -c httpd
$ rpm -qc pam

# rpm - RPM package manager
# List all packages installed
$ rpm -qa
# List all files deployed by a package
$ rpm -q --filesbypkg unzip-6.0-5.el6.x86_64
# Using package verification
$ [root@ingress ~]# rpm -V pam
....L....  c /etc/pam.d/fingerprint-auth
....L....  c /etc/pam.d/password-auth
....L....  c /etc/pam.d/smartcard-auth
....L....  c /etc/pam.d/system-auth
S.5....T.  c /etc/security/access.conf
S.5....T.  c /etc/security/limits.conf
•	 S : This means that the file size differs
•	 M : This means that the mode differs (includes permissions and file type)
•	 5 : This means that the digest (formerly MD5 sum ) differs
•	 D : This means indicates the device major/minor number mismatch
•	 L : This means indicates the readLink(2) path mismatch
•	 U : This means that the user ownership differs
•	 G : This means that the group ownership differs
•	 T : This means that mTime differs
•	 P : This means that caPabilities differs

# Using this list we can see that the pam . conf's file size, MD5 sum, and mtime
# (modify time) are not what was deployed by pam.rpm . This means that it is
# highly likely that the access.conf and limits.conf filesex has been modified after installation.

# The proc filesystem
$ cat /proc/filesystem

# Gathering general information
$ w # show who is logged on and what they are doing

# df - report file system space usage
$ df -h

# Showing available inodes
$ df -i

# free - display meomory utilization
root@ingress ~]# free
             total       used       free     shared    buffers     cached
Mem:       3907312    1259716    2647596        176     295064     623224
-/+ buffers/cache:     341428    3565884
Swap:      6160380          0    6160380

# ps - report a snapshot of current running processes
ps -efl # Print every process in long format
ps -U postfix -l # Printing a specific user's processes
ps -U postfix -o pid,user,pcpu,vsz,cmd # Printing processes with performance information

# Networking
$ ip addr show dev eth0 # Show IP address configuration for a specific device
[root@ingress ~]# ip addr show dev eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP qlen 1000
    link/ether 00:50:56:84:b3:07 brd ff:ff:ff:ff:ff:ff
    inet 128.122.144.40/24 brd 128.122.144.255 scope global eth0

# Show routing configuration
$ ip route show
[root@ingress ~]# ip route show
128.122.144.0/24 dev eth0  proto kernel  scope link  src 128.122.144.40 
169.254.0.0/16 dev eth0  scope link  metric 1002 
default via 128.122.144.1 dev eth0 

# Show network statistics for a specified device
$ [root@ingress ~]# ip -s link show dev eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP qlen 1000
    link/ether 00:50:56:84:b3:07 brd ff:ff:ff:ff:ff:ff
    RX: bytes  packets  errors  dropped overrun mcast   
    6999636302 109271098 0       0       0       0       
    TX: bytes  packets  errors  dropped carrier collsns 
    7775993852 12350078 0       0       0       0  

# netstat - network statistic
$ netstat -na # Print network connections
$ netstat -nlp --tcp # Print all ports listening for tcp connections
# netstat -nlp --tcp 5 # add delay to the statistic

# Performance
# iotop - a simple top-like I/O monitor
$ iotop -oq -n2 # Print ONLY the process using I/O without clearing the screen for each iteration

# iostat - report I/O and CPU statistics
$ iostat -t 1 2
$ iostat -c 1 2
$ iostat -p sda -tx

# vmstat - report virtual memory statistics
$ vmstat 1 3
$ vmstat -stats

# sar -collect, report, or save system activity information
[root@ingress ~]# sar | head -6
$ sar | head -6
Linux 2.6.32-754.9.1.el6.centos.plus.x86_64 (ingress.es.its.nyu.edu) 	03/02/2019 	_x86_64_	(2 CPU)

12:00:01 AM     CPU     %user     %nice   %system   %iowait    %steal     %idle
12:05:01 AM     all      0.05      0.00      0.10      0.01      0.00     99.84
12:10:01 AM     all      0.05      0.00      0.09      0.01      0.00     99.85
12:15:01 AM     all      0.06      0.00      0.09      0.01      0.00     99.85

$ sar -f /var/log/sa/sa13 # To run against the specified file.
# the file specified was /var/log/sa/sa13 ; this file contains
# statistics for the 13th day of the current month.

# -b : This prints I/O statistics similar to the iostat command
# -n ALL : This prints network statistics for all network devices
# -R : This prints memory utilization statistics
# -A : This prints all statistics gathered. It is essentially equivalent to running
# sar -bBdHqrRSuvwWy -I SUM -I XALL -m ALL -n ALL -u ALL -P ALL

# 3
# Troubleshooting a Web Application
# Data gathering
$ rpm -qa | egrep "(maria|mysql)"
$ rpm -ql mariadb-server | grep "libexec/mysqld"

# Validating PHP
$ rpm -qa | grep php
$ ps -elf | grep php
$ httpd -M | grep php
$ cd /etc/httpd/
$ ls -la
$ grep -r "log" /etc/httpd/*

# Reviewing the logs
$ tail -f /var/log/httpd 

# Using curl to call our web application
$ curl -v https://git.cfs.its.nyu.edu

# 4 
# Troubleshooting Performance Issues
# Performance
# 1- Application
# 2- CPU
# 3- Memory
# 4- Disk
# 5- Network

# 1- Application
# While creating a list of performance categories, I ordered them by areas that I see
# most often. Every environment is different, but in my experience, the application
# can often be a primary source of performance issues.

# 2- CPU
# CPU is a very common performance bottleneck. Sometimes, issues are strictly
# CPU-based, and at other times, there are instances where an increase in CPU
# usage is a symptom of another issue.
# The most common command to investigate CPU utilization is the top command.
# The primary role of this command is to identify the CPU utilization of the processes

# Top - a single command to look at everything
# The most common command to investigate CPU utilization is the top command.
# The primary role of this command is to identify the CPU utilization of the processes


top - 12:57:00 up 52 days, 20:52,  2 users,  load average: 0.00, 0.00, 0.00
Tasks: 131 total,   1 running, 130 sleeping,   0 stopped,   0 zombie
Cpu(s):  0.0%us,  0.2%sy,  0.0%ni, 99.8%id,  0.0%wa,  0.0%hi,  0.0%si,  0.0%st
Mem:   3907312k total,  1473096k used,  2434216k free,   296396k buffers
Swap:  6160380k total,        0k used,  6160380k free,   815988k cached

# us – User: This number is the percentage of CPU being consumed by the
processes in the user mode. In this mode, applications are not able to access
the underlying hardware and are required to use system APIs (a.k.a system
calls) to perform privileged executions. When executing these system calls,
the execution will be part of the system CPU utilization.

# sy – System: This number is the percentage of CPU being consumed by kernel
mode execution. In this mode, systems can directly access the underlying
hardware; this mode is generally reserved for trusted OS processes.

# ni – Nice user processes: This number is the percentage of CPU time being
consumed by user processes that have had a nice value set. The us% value is
specifically for processes that have not had their niceness values modified
from the original value.

# id – Idle: This number is the percentage of CPU time spent being idle.
Essentially, it is the amount of CPU time spent not being utilized.

# wa – Wait: This number is the percentage of CPU time spent waiting. This is
typically high when many processes are waiting for I/O devices. I/O wait
states do not just refer to hard disks, but rather to all I/O devices including
hard disks.

# hi – Hardware interrupts: This number is the percentage of CPU time being
consumed by hardware interrupts. Hardware interrupts are signals from
system hardware, such as hard drives or network devices, that are sent to
the CPU. These interrupts signal that there are events that require CPU time.

# si – Software interrupts: This number is the percentage of CPU time
being consumed by software interrupts. Software interrupts are similar to
hardware interrupts; however, they are triggered by a signal sent by the
running processes to the kernel.

# st – Stolen: This number specifically applies to Linux systems running as a
virtual machine. This number is the percentage of CPU time stolen from this
machine by the host. This number is usually present when the host machine
itself is running into CPU contention. This can also happen in some cloud
environments as a method of enforcing resource limitations.
#

$ top -n 1

# Determining the number of CPUs available

# cat /proc/cpuinfo

# lscpu - Another way to look at CPU info
$ lscpu

# ps - Drill down deeper on individual processes with ps
[root@ingress ~]# ps -lf 6545
F S UID         PID   PPID  C PRI  NI ADDR SZ WCHAN  STIME TTY        TIME CMD
1 S root       6545      1  0  80   0 - 81082 sys_rt Jan08 ?          0:00 /opt/tivoli/tsm/client/ba/bin/dsmcad

# Using ps to determine process CPU utilization
$ ps -o state,user,pid,ppid,nice,%cpu,cmd -p 3000,3001
$ ps --forest -eo user,pid,ppid,%cpu,cmd

# Digging deeper with ps
$ ps --forest -eo user,pid,ppid,%cpu,cmd

# 3 Memory
# After application and CPU utilization, memory utilization is a very common source
# of performance degradation. In the CPU section, we utilized top quite extensively,
# and while top can also be used to identify system and process memory utilization,
# in this section, we will be using other commands.

# free – Looking at free and used memory
$ free -m

# Checking for oomkill

# ps - Checking individual processes memory utilization
$ $ ps -eo user,pid,ppid,%mem,rss,vsize,comm | grep lookbusy

# %mem: This is the percentage of system memory that the process is using.
# rss: This is the amount of the resident site size of the process, which essentially means the amount of memory used by the process that is not swappable.
# vsize: This is the amount of virtual memory size; it contains the amount of memory that the process is fully using irrespectively of whether this
 memory is a part of the physical memory or of the swap memory.
# comm: This option is similar to cmd with the exception that it does not display the command-line arguments.

# vmstat – Monitoring memory allocation and swapping
$ vmstat -n 10 5

[root@ingress ~]# vmstat -n 10 5
procs -----------memory---------- ---swap-- -----io---- --system-- -----cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 2435740 296396 816276    0    0     0     2    3    3  0  0 100  0  0	
 0  0      0 2435420 296396 816280    0    0     0    19   79   75  0  0 100  0  0	
 0  0      0 2436520 296396 816280    0    0     0     2   55   58  0  0 100  0  0

# Memory
° ° swpd : Amount of memory written to swap
° ° free : Amount of unused memory
° ° buff : Amount of memory used as buffers
° ° cache : Amount of memory used as cache
° ° inact : Amount of inactive memory
° ° active : amount of active memory
# Swap
° ° si : Amount of memory swapped in from disk
° ° so : Amount of memory swapped to disk

# Putting it all together
# Finding the processes that utilize the most memory with ps
$ ps -eo rss,vsize,user,pid,cmd | sort -nk 1 | tail -n 5

# 4 DISK
# iostat – CPU and device input/output statistics
$ iostat -x 10 3

# The iostat command is an essential command for troubleshooting disk performance issues and is similar to vmstat in terms of both the usage and the
# information that it provides. Like vmstat , iostat when executed is followed by two numbers, the first being the delay in report generation and the second being
# the number of reports to generate.

# CPU details
# The iostat command will display CPU statistics along with I/O statistics. This is
# yet another command that can be utilized to troubleshoot CPU utilization. This is
# particularly useful when the CPU utilization indicates high I/O wait time.

# Reviewing I/O statistics
# To start reviewing the I/O statistics, let's start with the first two reports. I am including
# the CPU utilization below to help indicate where each report starts as it is the first item in each statistics report.

# The extended statistics output has many columns, to make this output a little easier
# to understand, let's break down what these columns tell us.
•	 rrqm/s: Number of read requests per second that are merged and queued
•	 wrqm/s: Number of write requests per second that are merged and queued
•	 r/s: Number of read requests per second completed
•	 w/s: Number of write requests per second completed
•	 rkB/s: Number of reads in kilobytes per second
•	 wkB/s: Number of writes in kilobytes per second
•	 avgr-sz: Average size (in sectors) of requests made to the device
•	 avgqu-sz: Average queue length of requests made to the device
•	 await: Average time in milliseconds that requests wait for to be served
•	 r_await: Average time in milliseconds that read requests wait for to
be serviced
•	 w_await: Average time in milliseconds that write requests wait for to
be serviced
•	 svctm: This field is invalid and is slated to be removed; it should not be
trusted or used
•	 %util: Percentage of CPU time spent while I/O requests are being serviced
by this device. A device can only be at most 100% utilized

$ lvdisplay
$ pvdisplay

# ps – Using ps to identify processes utilizing I/O

•	 Uninterruptible sleep ( D ): Processes generally in a sleep state when waiting for I/O
•	 Running or Runnable ( R ): Processes on the run queue
•	 Interruptible sleep ( S ): Processes waiting for an event to complete but not blocking CPU or I/O
•	 Stopped ( T ): Processes that are stopped by a job control system such as the jobs command
•	 Paging ( P ): Processes that are current paging; however, this is less relevant on newer kernels
•	 Dead ( X ): Processes that are dead, this should never be seen, as dead processes should not show up when running ps
•	 Defunct ( Z ): Zombie processes that are terminated but left in an undead state


$ ps -elf | grep " D "
$ ps -elf -forest


$ cat /proc/16053/io

# iotop – A top top-like command for disk i/o
# Since these processes are starting and stopping so frequently, we can use the iotop
# command to identify which processes are utilizing I/O the most.
$ iotop

# Using iostat to determine whether there is a I/O bandwidth problem
# The first command that we will run is iostat , as this will first validate for us
# whether there is in fact an issue or not.

$ iotop -x 10 3

# Using iotop to determine which processes are consuming disk bandwidth
# Now that we have determined that a sizeable amount of CPU time is being spent
# waiting for I/O, we should now focus on what processes are utilizing disks the most.
# To do this, we will use the iotop command.

# Using ps to understand more about processes
# Now that we have identified a process that is using a significant amount of I/O,
# we can investigate the details of this process with the ps command. We will once
# again use the ps command with the --forest flag to show the parent and child process relationship.
$ ps -elf --forest

# NETWORK
# ifstat – Review interface statistics
# When it comes to a network, there are about four metrics that can be used to measure throughput.
•	 Received Packets: Number of packets received by the interface
•	 Sent Packets: Number of packets sent out by the interface
•	 Received Data: Amount of data received by the interface
•	 Sent Data: Amount of data sent by the interface
# There are many commands that can provide these metrics, everything from ifconfig or ip to netstat . A very useful utility that specifically outputs
# these metrics is the ifstat command.

# sar – System activity report
$ cat /etc/cron.d/sysstat
# ls -ls /var/log/sa/

# CPU
# To look at CPU statistics with the sar command, we can simply use the –u (CPU Utilization) flag.
$ sar -u

# Memory
# To display memory statistics, we can execute the sar command with the –r (memory) flag.
$ sar -r

# Disk
# To show disk statistics for today, we can use the –d (block device) flag. 
$ sar -d

# Network
# To show network statistics, we will need to execute the sar command with the –n DEV flag.
$ sar -n DEV


# 5
# Network Troubleshooting

# The nsswitch.conf file is a configuration that allows administrators to configure which backend systems to use in order to look up items such as users, groups,
# netgroups, hostnames, and services. For example, if we wanted to configure a system to use ldap to look up user groups, we could do that by changing the values in the
# /etc/nsswitch.conf file.

[blog]$ grep group /etc/nsswitch.conf
group: files sss

# Based on the output of the preceding grep command, the blog system is configured to use local group files and then the SSSD service to look up user groups. To add
# ldap to this configuration, simply add it to the list in the order desired (that is, ldap files sss ).

# Testing port connectivity with cURL
$curl -v telnet://192.168.33.12:3306

# Showing current network connections with netstat
$ netstat -na

Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address               Foreign Address             State      
tcp        0      0 0.0.0.0:22                  0.0.0.0:*                   LISTEN 

# The output of netstat is split into six columns, the first being Proto, which shows
the sockets protocol. In the snippet above, the socket is using the TCP protocol.

# The second column Recv-Q is a count of bytes received but not copied by the
application by using this socket. This is basically the number of bytes waiting
between the kernel receiving the data from the network and the application
accepting it.

# The third column Send-Q is a count of bytes sent but not acknowledged by the
remote host. Basically, the data has been sent to a remote host, but the local host
has not received the remote host's acceptance of this data.

# The fourth column is Local Address, which is the local server's address used for the
socket. Our snippet shows the local host address as 127.0.0.1 and the port as 25 .

# The fifth column is the Foreign Address or remote address. This column lists the
remote server's IP and port. Because of the type of example that we used earlier,
this is listed as IP 0.0.0.0 and port * , which is a wildcard, meaning anything.

# Using netstat to watch for new connections
$ netstat -na 5 | grep 3306

# Breakdown of netstat states
Before going too far, we should take a quick look at the different netstat states and
what they mean. The following is a full list of states used by netstat :
•	 ESTABLISHED : The connection has been established and can be used for
data transfer
•	 SYN_SENT : The TCP socket is attempting to establish a connection to the
remote host
•	 SYN_RECV : A TCP connection request has been received from the remote host
•	 FIN_WAIT1 : The TCP connection is closing
•	 FIN_WAIT2 : The TCP connection is waiting for the remote host to close
the connection
•	 TIME_WAIT : The socket is waiting after being closed for any outstanding
network packets
•	 CLOSE : The socket is no longer being used
•	 CLOSE_WAIT : The remote end has closed its connection, and the local socket
is being closed
•	 LAST_ACK : The remote end has initiated closing the connection, and the local
system is waiting for a final acknowledgement
•	 LISTEN : The socket is being used to listen for incoming connections
•	 CLOSING : Both the local and the remote sockets are closed, but not all data
has been sent
•	 UNKNOWN : Used for sockets in an unknown state


# Capturing network traffic with tcpdump
$ tcpdump -nvvvv


# Taking a look at the server's network interfaces
$ ip link show
$ ip addr show eth0
$ ip route get 192.168.1.12

# Specifying the interface with tcpdump
# tcpdump captures network traffic from the enp0s8 interface; we can do this with the -i (interface) flag. We will also use
# the -w (write) flag to write the captured data to a file.
$ tcpdump -nvvv -i enp0s8 -w /var/tmp/chapter5.pcap
# Reading the capture data
$ tcpdump -nvvv -r /var/tmp/chapter5.pcap

# Tracing network connections with tcpdump
$ tcpdump -i enp0s8 -w /var/tmp/db-capture.pcap
$ tcpdump -nnvvv -r /var/tmp/db-capture.pcap port 3306
$ tcpdump -nnvvv -r /var/tmp/db-capture.pcap port 3306 and host 192.168.33.11
$ tcpdump -i any -w /var/tmp/alltraffic.pcap
$ tcpdump -nnvvv -r /var/tmp/alltraffic.pcap host 192.168.33.11
$ tcpdump -i any port 3306
$ tcpdump -nnvvv -i enp0s8 port 3306 and host 192.168.33.11
$ tcpdump -nnvvv -i any port 3306 and host 192.168.33.11

# Routing
How does an SYN packet arrive on one interface and an SYN-ACK get returned from
another? One possible answer is that this is due to a misconfiguration in the routing
definitions on the database server.
Every operating system that supports networking maintains something called a
routing table. This routing table is a collection of defined network routes that a
packet should take. To give a bit of context around this concept, let's use the two
interfaces enp0s3 and enp0s8 as examples.

$ ip addr show enp0s8

# Viewing the routing table
$ netstat -nr
[root@ingress ~]# netstat -nr
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
128.122.144.0   0.0.0.0         255.255.255.0   U         0 0          0 eth0
169.254.0.0     0.0.0.0         255.255.0.0     U         0 0          0 eth0
0.0.0.0         128.122.144.1   0.0.0.0         UG        0 0          0 eth0

# Utilizing IP to show the routing table
$ ip route show
[root@ingress ~]# ip route show
128.122.144.0/24 dev eth0  proto kernel  scope link  src 128.122.144.40 
169.254.0.0/16 dev eth0  scope link  metric 1002 
default via 128.122.144.1 dev eth0 

[root@ingress ~]# ip route get 128.122.144.40
local 128.122.144.40 dev lo  src 128.122.144.40 
    cache <local>  mtu 65520 hoplimit 64


[root@ingress network-scripts]# cat ifcfg-eth0 
DEVICE=eth0
HWADDR=00:50:56:84:B3:07
NM_CONTROLLED=yes
ONBOOT=yes
IPADDR=128.122.144.40
BOOTPROTO=none
NETMASK=255.255.255.0
TYPE=Ethernet
GATEWAY=128.122.144.1
DNS1=128.122.253.24
DNS2=128.122.253.79
NETWORKING_IPV6=no
IPV6INIT=no
USERCTL=no

# 6
# Diagnosing and Correcting Firewall Issues
$ tcpdump -nnnvvv -i any port 22
$ tcpdump -nnnvvv -i any port 3306
$ tcpdump -nnnvvv -i any host 192.168.33.11

# Show iptables rules being enforced
# Now that we know that the iptables service is Active and running, we should also
# look at the iptables rules that are defined and being enforced. To do this, we will
# use the iptables command with the –L (list) and –n (numeric) flags:
$ iptables -L -nv

# Understanding iptables rules
# Before we get into the individual rules, we should first cover a few general rules of iptables and firewalls.

# Ordering matters
The first important rule to know is that ordering matters. If we look at the data
returned by iptables -L -n , we could see that there are multiple rules, the
order of which those rules are in determines how that rule is interpreted.

I like to think of iptables as a checklist; when a packet is received iptables will
go through the checklist from top to bottom. When it finds a rule that matches the
condition, it applies that rule.

This is one of the most common mistakes people make when using iptables ,
putting rules outside of the top to bottom order.

# Default policies
In general, iptables is used in two ways, either all traffic unless specifically blocked
is allowed, or all traffic unless specifically allowed is blocked. These methodologies
are called a default allow and default deny policy.
It is acceptable to use either policy depending on the desired use of the Linux
firewall. In general however, the default deny policy is often considered the more
secure approach, as this policy requires a rule to be added for each type of access
required for the server in question.

# Breaking down the iptables rules
Since iptables processes rules from the top down, to better understand the rules
in place we are going to take a look at the iptables rules from the bottom up:

Chain FORWARD (policy ACCEPT)
target 	prot 	opt 		source 		destination
REJECT  all 	-- 		0.0.0.0/0	0.0.0.0/0	reject-with icmp-host-prohibited


The first rule we see says REJECT all protocols from any source to any destination
for the FORWARD chain. Does this mean that iptables is going to block everything?
Yes, but only for packets that are being forwarded.

The iptables command categorizes network traffic types into tables and chains.
Tables consist of the high-level operations being performed such as filtering,
network address translation, or altering packets.

Within each table, there are also several "chains". The chains are used to define the
type of traffic to apply the rule to. In the case of the FORWARD chain, this matches
traffic that is being forwarded, which is commonly used for routing.

The next chain with rules applied is the INPUT chain:

# 7
# Filesystem Errors and Recovery

# A Mounted filesystem

$ cat /proc/mounts

# Using fdisk to list available partitions
# We can verify this by looking at the /dev/sda device that is using the fdisk

$ fdisk -l /dev/sda
$ ls /boot/
$ mount | grep boot
root@ingress network-scripts]# mount | grep boot
/dev/sda1 on /boot type ext4 (rw)

[root@ingress network-scripts]# mount | grep "home"
/dev/mapper/vg0-lv_home on /home type ext4 (rw)

# NFS – Network Filesystem
Looking at the /data filesystem we can see that the filesystem type is set to nfs4 .
This filesystem type means that the filesystem is a Network Filesystem (NFS).
NFS is a service that allows a server to share an exported directory with other remote
servers. The nfs4 filesystem type is a special filesystem that allows the remote
servers to access this service as if it was a standard filesystem.
The 4 in the filesystem type denotes the version to use, which means the remote
server is to use Version 4 of the NFS protocol.

NFS and network connectivity
Just as with the network troubleshooting, our first test will be to ping the NFS server
to see if we get a response; but the question is: What server should we ping?
The answer is in the device name that the filesystem is mounted with
( 192.168.33.13:/nfs ). When mounting an NFS filesystem, the device is in the
format of <nfs server>:<shared directory> . For our example, this means that
our /data filesystem is mounting the /nfs directory from the server 192.168.33.13 .
To test connectivity, we can simply ping the IP 192.168.33.13 :
[db]# ping 192.168.33.13
PING 192.168.33.13 (192.168.33.13) 56(84) bytes of data.

$ grep nfs /etc/services

[root@ingress network-scripts]# grep nfs /etc/services
nfs             2049/tcp        nfsd shilp      # Network File System
nfs             2049/udp        nfsd shilp      # Network File System
nfs             2049/sctp       nfsd shilp      # Network File System

$ curl -vk telnet://192.168.33.13:2049

$ netstat -na | grep 192.168.33.13

# NFS server configuration
$ systemctl status nfs

# Exploring /etc/exports
Since the NFS service is running and healthy, the next step is to check the
configuration that defines which directories are exported and how they are exported;
the /etc/exports file:
[nfs]# ls -la /etc/exports
-rw-r--r--. 1 root root 40 Apr 26 08:28 /etc/exports
[nfs]# cat /etc/exports
/nfs
192.168.33.0/24(rw,no_root_squash)
The format of this file is actually similar to the output of the showmount command.

•	 rw : This allows both reads and writes to be performed on the shared
directory
•	 no_root_squash : This disables root_squash ; root_squash is a system that
maps the root user to an anonymous user

One interesting fact has surfaced while performing an ls on the /etc/exports file:
[nfs]# ls -la /etc/exports
-rw-r--r--. 1 root root 40 Apr 26 08:28 /etc/exports

# Identifying the current exports
A very common scenario is where someone makes a change to this file and simply
forgets to run the commands to refresh the exported filesystems. We can identify
whether this is the case by using the exportfs command:
[nfs]# exportfs -s
/nfs 192.168.33.0/24(rw,wdelay,no_root_squash,no_subtree_
check,sec=sys,rw,secure,no_root_squash,no_all_squash)

# Making mounts permanent
Currently, even though we mounted the NFS share with the mount command, this
mounted filesystem is not considered persistent. The next time this system reboots,
the NFS mount will not be remounted.
That is because as a system boots up, part of the boot process is to read the
/etc/fstab file and mount any filesystems defined within it.
To better understand how this works, let's look at the /etc/fstab file on the database server:
[db]# cat /etc/fstab
#
# /etc/fstab
# Created by anaconda on Mon Jul 21 23:35:56 2014
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more
info
#
/dev/mapper/os-root 	/	xfs	defaults 	1 1
UUID=be76ec1d-686d-44a0-9411-b36931ee239b /boot defaults	1 2
/dev/mapper/os-swap swap 	swap  defaults 	0 0
192.168.33.13:/nfs /data	nfs   defaults  0 0

# Finding the NFS log messages

$ cd /var/log
$ grep -rc nfs ./*


# Recovering the filesystem
Now that we know why the filesystem is in the Read-Only mode, we can resolve it.
Forcing the filesystem to go from Read-Only to Read-Write is actually pretty easy.
However, because we don't know all of the circumstances around the failure that
caused the filesystem to go into the Read-Only mode, we must be careful.
Recovering from filesystem errors can be extremely tricky; if not done properly, we
could easily find ourselves in a situation where we have corrupted the filesystem or
in other ways caused partial or even full data loss.
Since we have multiple filesystems in the Read-Only mode, we will first start
with the /boot filesystem. The reason we are starting with the /boot filesystem is
because this is technically the best filesystem to experience data loss. Since the /boot
filesystem is only used during the server boot process, we can simply ensure that we
do not reboot this server before the /boot filesystem can be recovered.
Whenever possible, it is always best to back up the data before taking any action.
In the next steps, we are going to assume that the /boot filesystem is backed up
periodically.

# Unmounting the filesystem
To recover this filesystem, we will perform three steps. In the first step, we will
unmount the /boot filesystem. By unmounting the filesystem before taking any
additional steps, we will ensure that the filesystem is not being actively written
to. This step will greatly reduce the chances of filesystem corruption during this
recovery process.
However, before unmounting the filesystem, we need to make sure that no
applications or services are trying to write to the filesystem we are attempting
to recover.

# To ensure this, we can use the lsof command. The lsof command is used to list
open files; we can look through this list to identify if any files in the /boot filesystem are open.
If we simply run lsof with no options, it will print all of the current open files:
[nfs]# lsof
COMMAND	 PID  TID	USER FD TYPE DEVICE
SIZE/OFF      NODE NAME

systemd		1	root cwd DIR 253,1
4096		128 /

By adding the –r (repeat) flag to lsof , we are telling it to run in a repetitive mode.
We can then pipe this output to the grep command where we can filter the output
for files that are open on the /boot filesystem:
[nfs]# lsof -r | grep /boot

$ lsof -r | grep /boot

# If the preceding command does not produce any output for a while, it is safe to
proceed with unmounting the filesystem. If the command does print any open files,
it is best to find the appropriate processes reading/writing to the filesystem and stop
them before unmounting the filesystem.
Since our example has no open files on the /boot filesystem, we can proceed with
unmounting the /boot filesystem. To do this, we will use the umount command:

$ umount /boot

Luckily the umount command finished with no errors. If files were actively being
written we might have received an error when unmounting. Generally, this error
consists of a message that states that the device is busy. To validate that the
filesystem was successfully unmounted, we can use the mount command again:

$ mount | grep /boot

Now that the /boot filesystem is unmounted, we can perform the second step in our
recovery process. We can now check and repair the filesystem.

# Filesystem checks with fsck
Linux has a very useful filesystem check command that can be used to check and
repair filesystems. This command is called fsck .
The fsck command, however, is not actually just one command. Each filesystem
type has its own methods of checking consistency and repairing issues. The
fsck command is simply a wrapper that calls the appropriate commands for
the filesystem in question.

For example, when the fsck command is run against an ext4 filesystem, the
command being executed is actually e2fsck . The e2fsck command is used
for the ext2 through ext4 filesystem types.

We can call e2fsck in two ways, either directly or indirectly via the fsck command.
In this example, we will use the fsck method, as this can be used for almost all
filesystems supported by Linux.

To use the fsck command to simply check the filesystem for consistency, we can run
it with no flags and specify the disk device to be checked:

$ fsck /dev/sda1
fsck from util-linux 2.20.1
e2fsck 1.42.9 (4-Feb-2014)
cloudimg-rootfs: clean, 85858/2621440 files, 1976768/10485504 blocks

In the preceding example, we can see that the filesystem did not identify any errors.
If it did, we would have been asked if we wanted the e2fsck utility to correct those
errors.
If we wanted to, we could have fsck automatically repair the issues found by
passing it the –y (yes) flag:

$ fsck -y /dev/sda1
fsck from util-linux 2.20.1
e2fsck 1.42 (29-Nov-2011)
/dev/sda1 contains a file system with errors, check forced.
Pass 1: Checking inodes, blocks, and sizes
Inode 2051351 is a unknown file type with mode 0137642 but it looks
like it is really a directory.
Fix? yes
Pass 2: Checking directory structure
Entry 'test' in / (2) has deleted/unused inode 49159.
Clear? yes
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/sda1: ***** FILE SYSTEM WAS MODIFIED *****
/dev/sda1: 96/2240224 files (7.3% non-contiguous), 3793508/4476416 blocks

At this point, the e2fsck command will attempt to correct any errors it finds. Luckily
from our example, the errors were able to be corrected; however, there are occasions
where this is not the case.

# The fsck and xfs filesystems
When the fsck command is run against an xfs filesystem; the outcome is actually quite different:
When the fsck command is run against an xfs filesystem; the outcome is actually
quite different:

$ fsck /dev/md127
fsck from util-linux 2.23.2
If you wish to check the consistency of an XFS filesystem or
repair a damaged filesystem, see xfs_repair(8).

The xfs filesystem is different from the ext2/3/4 family of filesystems, in that a
consistency check is performed each time the filesystem is mounted. This does not
mean that you cannot check and repair the filesystem manually. To check an xfs
filesystem, we can use the xfs_repair utility:

$ xfs_repair -n /dev/md127
Phase 1 - find and verify superblock...
Phase 2 - using internal log
- scan filesystem freespace and inode maps...
- found root inode chunk
Phase 3 - for each AG...
- scan (but don't clear) agi unlinked lists...
- process known inodes and perform inode discovery...
- agno = 0
- agno = 1
- agno = 2
- agno = 3
- process newly discovered inodes...
Phase 4 - check for duplicate blocks...
- setting up duplicate extent list...
- check for inodes claiming duplicate blocks...
- agno = 0
- agno = 1
- agno = 2
- agno = 3

No modify flag set, skipping phase 5
Phase 6 - check inode connectivity...
- traversing filesystem ...
- traversal finished ...
- moving disconnected inodes to lost+found ...
Phase 7 - verify link counts...
No modify flag set, skipping filesystem flush and exiting

When executed with the –n (no modify) flag followed by the device to check, the
xfs_repair utility will only validate the consistency of the filesystem. When run
in this mode it simply will not attempt to repair the filesystem.
To run xfs_repair in a mode that will repair the filesystem simply omit the –n flag,
as follows:

$ xfs_repair /dev/md127
Phase 1 - find and verify superblock...
Phase 2 - using internal log
- zero log...
- scan filesystem freespace and inode maps...
- found root inode chunk
Phase 3 - for each AG...
- scan and clear agi unlinked lists...
- process known inodes and perform inode discovery...
- agno = 0
- agno = 1
- agno = 2
- agno = 3
- process newly discovered inodes...
Phase 4 - check for duplicate blocks...
- setting up duplicate extent list...
- check for inodes claiming duplicate blocks...
- agno = 0
- agno = 1
- agno = 2
- agno = 3
Phase 5 - rebuild AG headers and trees...
- reset superblock..

Phase 6 - check inode connectivity...
- resetting contents of realtime bitmap and summary inodes
- traversing filesystem ...
- traversal finished ...
- moving disconnected inodes to lost+found ...
Phase 7 - verify and correct link counts...
Done
From the output of the preceding xfs_repair command it seems our /boot
filesystem did not require any repair process.

# How do these tools repair a filesystem?
You might think that it was quite easy to repair this filesystem with tools such as
fsck and xfs_repair . The reason for that is simply due to the design of filesystems
such as xfs and ext2/3/4 . Both xfs and the ext2/3/4 family are journaling
filesystems; what this means is that these types of filesystems will keep a log of
changes being made to filesystem objects (such as files, directories, and so on).
These changes will be kept in this log until the changes are committed to the main
filesystem. The xfs_repair utility simply looks through this log and replays the last
changes that were not committed to the main filesystem. These filesystem journals
allow the filesystem to be very resilient in cases such as unexpected power loss or a
reboot of the system.
Unfortunately, sometimes the filesystem's journal and tools such as xfs_repair are
not enough to correct the situation.
In cases like these, there are some more options such as running the repair in a
forceful mode. However, these options should always be reserved for a last ditch
effort as they can sometimes in themselves cause filesystem corruption.
If you do find yourself with a corrupted and unrepairable filesystem, it might simply
be best to recreate the filesystem and restore backups, if you have backups that is...

# Mounting the filesystem
Now that the /boot filesystem has been checked and repaired, we can simply
remount it to validate that the data is correct. To do this, we can simply run the
mount command followed by /boot :
[nfs]# mount /boot
[nfs]# mount | grep /boot
/dev/md127 on /boot type xfs (rw,relatime,seclabel,attr2,inode64,noquota)

When a filesystem is defined in the /etc/fstab file, the mount and umount
commands can be called with just the mount point. This will cause these two
commands to mount or unmount the filesystem according to it's definition
within the /etc/fstab file.
It appears from the output of mount that our /boot filesystem is now Read-Write
rather than Read-Only . If we perform an ls command, we should also still see our
original data:
[nfs]# ls /boot
config-3.10.0-229.1.2.el7.x86_64	initrd-plymouth.img
config-3.10.0-229.el7.x86_64	
229.1.2.el7.x86_64.gz symvers-3.10.0-
grub
symvers-3.10.0-229.el7.x86_64.gz
grub2
3.10.0-229.1.2.el7.x86_64 System.map-
initramfs-0-rescue-3f370097c831473a8cfec737ff1d6c55.img
3.10.0-229.el7.x86_64 System.map-
initramfs-3.10.0-229.1.2.el7.x86_64.img
rescue-3f370097c831473a8cfec737ff1d6c55 vmlinuz-0-
initramfs-3.10.0-229.1.2.el7.x86_64kdump.img
229.1.2.el7.x86_64 vmlinuz-3.10.0-
initramfs-3.10.0-229.el7.x86_64.img
vmlinuz-3.10.0-229.el7.x86_64
initramfs-3.10.0-229.el7.x86_64kdump.img

It appears that our recovery steps were a success! Now that we have tested them
with the /boot filesystem, we can move to repairing the /nfs filesystem.

# Repairing the other filesystems
The steps to repair the /nfs filesystem are actually going to be the same as the /boot
filesystem with only one major difference, as follows:

$ lsof -r | grep nfs
rpc.statd 1075 rpcuser cwd	DIR	253,1
40 592302 /var/lib/nfs/statd

# When checking for open files on the /nfs filesystem with lsof , we might not see
the NFS service processes. However, there is a high likelihood that the NFS service
will attempt to access files within this shared filesystem after the lsof command is
stopped. To prevent this scenario, it is always best (when possible) to stop the NFS
service when performing any changes to a shared filesystem:

$ systemctl stop nfs
# xfs_repair /dev/md0/nfs
Phase 1 - find and verify superblock...
Phase 2 - using internal log
- zero log...
- scan filesystem freespace and inode maps...
- found root inode chunk
Phase 3 - for each AG...
- scan and clear agi unlinked lists...
- process known inodes and perform inode discovery...
- agno = 0
- agno = 1
- agno = 2
- agno = 3
- process newly discovered inodes...
Phase 4 - check for duplicate blocks...
- setting up duplicate extent list...
- check for inodes claiming duplicate blocks...
- agno = 0
- agno = 1
- agno = 2
- agno = 3
Phase 5 - rebuild AG headers and trees...
- reset superblock...
Phase 6 - check inode connectivity...
- resetting contents of realtime bitmap and summary inodes

Once the filesystem has been repaired, we can simply remount it as follows:
[nfs]# mount /nfs
[nfs]# mount | grep /nfs
nfsd on /proc/fs/nfsd type nfsd (rw,relatime)
/dev/mapper/md0-nfs on /nfs type xfs (rw,relatime,seclabel,attr2,inode64,
noquota)
After remounting the /nfs filesystem, we can see the options show rw , which means
it is Read-Writable .

# Recovering the / (root) filesystem

The / or root filesystem is a little different. It is different because it is the top-level
filesystem that contains the majority of the Linux packages, binaries, and commands.
This means that we cannot simply unmount this filesystem without losing the tools
necessary to remount it.
For this reason, we will actually use the mount command to remount the / filesystem
without having to unmount it first:
[nfs]# mount -o remount /
In order to tell the mount command to unmount and then remount the filesystem, we
simply need to pass the –o (options) flag followed by the option remount . The –o flag
allows you to pass filesystem options such as rw or ro from the command line. When
we remount the / filesystem, we are simply passing the remount filesystem option:
# mount | grep root
/dev/mapper/md0-root on / type xfs (rw,relatime,seclabel,attr2,inode64,no
quota)
If we use the mount command to show the mounted filesystems, we can validate that
the / filesystem has been remounted with Read-Write access. Since the filesystem
type is xfs , the remount should have caused the filesystem to perform a consistency
check and repair. If we have any doubts of the integrity of the / filesystem, our next
step should be to simply reboot the NFS server.

If the server is unable to mount the / filesystem, the xfs_repair utility will be called
automatically.

$ systemctl start nfs
$ systenctl status nfs

# 8
# Hardware Troubleshooting

What is a RAID?
Redundant Array of Independent Disks (RAID) is often either a software- or
hardware-based system that allows users to take multiple disks and use them as one
device. The RAID can be configured in multiple ways, allowing for either greater
data redundancy or performance.
This configuration is commonly referred to as a RAID level. The different types of
RAID levels provide different functionality to get a better idea of the RAID levels.
Let's explore a few that are commonly used

RAID 0 – striping
RAID 0 is one of the simplest RAID levels to understand. The way RAID 0 works is
by taking multiple disks and combining them to act as one. When data is written to
the RAID device, the data is split and parts are written on each disk. To understand
this better, let's put together a simple scenario.
•	 If we had a simple RAID 0 device that consisted of five 500 GB drives, our
RAID device would be the size of all the five drives together—2500 GB or 2.5
TB. If we were to write a 50 MB file to the RAID device, 10 MB of the file's
data would be written to each disk at the same time.
This process is commonly referred to as striping. In the same context, when that
50 MB file is read from the RAID device, the read request will be processed by
each disk at the same time as well.
The ability to split a file and process parts of it to each disk at the same time provides
better performance of the write or read requests. In fact, because we have five disks,
the requests are faster by a multiple of 5.
A simple analogy to this would be if you had five people building a wall at equal
speed, they would be five times faster than a single person building the same wall.
While RAID 0 provides performance, it does not provide any data protection. If a
single drive in this RAID fails, the data from that drive is not available and such
a failure could result in complete data loss with RAID 0.
RAID 1 – mirroring
RAID 1 is another simple RAID level. Unlike RAID 0 where the drives are combined,
in RAID 1 the drives are mirrored. RAID 1 generally consists of two or more drives.
When data is written to the RAID device, the data is written to each device in
its entirety.
This process is referred to as mirroring, since the data is essentially mirrored on
all drives:
•	 Using the same scenario as before, if we had five 500 GB disk drives in a
RAID 1 configuration, the total disk size would be 500 GB. When we write
the same 50 MB file to the RAID device, each drive will get its own copy of
that 50 MB file.
•	 This also means that the write request will only be as fast as the slowest drive
in the RAID. With RAID 1, every drive must complete the write request
before it is considered complete.

	 Read requests, however, can be served by any one of the RAID 1 drives.
Because of this, a RAID 1 can sometimes provide read requests faster,
as each request can be performed by a different drive in the RAID.
RAID 1 provides the highest level of data resiliency, as it only requires one disk drive
to remain active during failures. Using our five-disk scenario, we could lose four
of the five disks and still rebuild and use the RAID. This is the reason why RAID 1
should be used when data protection is more important than disk performance.
RAID 5 – striping with distributed parity
RAID 5 is an example of a difficult-to-understand RAID level. RAID 5 works by
striping data across multiple disks such as RAID 0, but it also includes parity. Parity
data is special data that is generated by performing an exclusive OR operation on
the data written to the RAID device. The resulting data can be used to rebuild the
missing data from another drive.
•	 Using the same example as we did earlier, where we have five 500 GB hard
drives in a RAID 5 configuration, if we were to yet again write a 50 MB file,
each disk will receive 10 MB of data; this is exactly like RAID 0. However,
unlike RAID 0, parity data is also written to each disk. Because of the
additional parity data, the total data size available to the RAID is the total of
the four drives, with one drive's worth of data allocated to parity. In our case,
this would mean 2 TB of available disk space with 500 GB used for parity.
Often, there is a misconception that the parity data is written to a dedicated drive
with RAID 5. This is not the case. It is simply that the parity data size is a full disk's
worth of space. This data, however, is distributed against all disks.
A reason to use RAID 5 over RAID 0 is the fact that it is possible for the data to be
rebuilt if a single drive fails. The only problem with RAID 5 is if two drives fail, the
RAID cannot be rebuilt and may result in data loss.
RAID 6 – striping with double distributed
parity
RAID 6 is essentially the same type of RAID as RAID 5; however, the parity data is
doubled. By doubling the parity data, the RAID can survive up to two disk failures.
Since the parity is doubled if we were to take five 500 GB hard drives and place them
into a RAID 6 configuration, the available disk space would be 1.5 TB, the sum of 3
drives; the other 1 TB of data space would be occupied by two sets of parity data.

RAID 10 – mirrored and striped
RAID 10 (commonly known as RAID 1 + 0) is another very common RAID level.
RAID 10 is essentially a combination of both RAID 1 and RAID 0. With RAID 10
each disk has a mirror and data is striped across all of the mirrored drives. To
explain this we will use a similar example as above; however, we will do this
with six 500 GB drives.
•	 If we were to write a 30 MB file, it will be broken into 10 MB chunks and
striped to three RAID devices. These RAID devices are RAID 1 mirrors.
Essentially, a RAID 10 is numerous RAID 1 devices striped together in
a RAID 0 configuration.
The RAID 10 configuration is a good balance between performance and data
protection. In order for a complete failure to occur, both sides of a mirror must fail;
this means 2 sides of a RAID 1.
Considering the number of disks in the RAID the chances of this are less likely than
those of RAID 5. From a performance standpoint, RAID 10 still benefits from the
striping methodology and is able to write different chunks of a single file to each
disk, by increasing the write speed.
RAID 10 also benefits from having two disks with the same data; as with RAID 1,
when a read request is made either disk may serve that request allowing for
concurrent read requests to be handled by each disk independently.
The downside to RAID 10 is while it often can meet or exceed the performance of
RAID 5 it often takes more hardware to do this as each disk is mirrored and you
lose half of the total disk space to the RAID.
With our preceding example, our usable space for six 500 GB drives in a RAID 10
configuration would be 1.5 TB. Simply put, it is 50 percent of our disk capacity.
This same capacity is available with 4 drives for RAID 5.

Understanding /dev
The /dev directory is a special directory where the contents are created by the
kernel at installation time. This directory contains special files that allow users
or applications to interact with physical and sometimes logical devices.
If we look at the previous ls command's results, we can see that within the /dev
directory there are several files that begin with sd .
In the previous chapter, we learned that files that start with sd are actually seen as
SCSI or SATA drives. In our case, we have both /dev/sda and /dev/sdb ; this means,
on this system, there are two physical SCSI or SATA drives.
The additional devices /dev/sda1 , /dev/sda2 , /dev/sdb1 , and /dev/sdb2 are
simply partitions of those disks. In fact, with disk drives, a device name that ends
with a numeric value is often a partition of another device, just as /dev/sdb1 is a
partition of /dev/sdb . While there are of course some exceptions to this rule, it is
often safe to make this assumption when troubleshooting disk drives.

More than just disk drives
The /dev/ directory contains far more than just disk drives. If we look in /dev/ , we
can actually see quite a few common devices.
[nfs]# ls -F /dev

Device messages with dmesg
The dmesg command is a great command for troubleshooting hardware issues.
When a system initially boots, the kernel will identify the various hardware
devices available to that system.
As the kernel identifies these devices, the information is written to the kernel's
ring buffer. This ring buffer is essentially an internal log for the kernel. The
dmesg command can be used to print this ring buffer.
The following is an example output from the dmesg command; in this example,
we will use the head command to shorten the output to only the first 15 lines:
[nfs]# dmesg | head -15

$ dmesg | wc -l
$ dmesg | grep -C 5 sdb


# 9
# Using System Tools to Troubleshoot Applications
$ echo $?

# Exit codes
$ cat /var/tmp/exitcodes.sh
#!/bin/bash
touch /var/tmp/file.txt

# Tracing an application with strace
Since we know that the application is a compiled binary and we do not have the
source code, this makes reading the code within the application fairly difficult. What
we can do, however, is trace the system calls that the application is performing to see
if we can find any information as to why it is not starting.

# What is a system call?
System calls are the primary interface between an application and the kernel. Simply
put, a system call is a method of requesting the kernel to perform an action.
Most applications do not need to worry about system calls, as system calls are
generally called by low-level libraries, such as the GNU C Library. While the
programmer need not worry about system calls, it is important to know that every
action performed by an application drills down to some sort of system call.
This is important to know because we can trace these system calls to determine what
exactly an application is doing. Much like we use tcpdump to trace network traffic on
a system, we can use a command called strace to trace the system calls of a process.
To get the feel of strace , let's use strace to perform a system call trace on our
exitcodes.sh script from earlier. To do this, we will run the strace command
followed by the exitcodes.sh script.
When executed, the strace command will start up and then execute the exitcodes.
sh script. While the exitcodes.sh script is running, the strace command will print
every system call and the arguments provided to them from the exitcodes.sh script:
$ strace /var/tmp/exitcodes.sh

Using strace to identify why the application
will not start
Earlier, when we ran strace , we simply provided it with a command to execute.
This is one way you can invoke strace , but what do you do if the process is
already running? Well, strace can also trace running processes.
When tracing an existing process, we can start strace with the –p (process) flag
followed by the process ID to trace. This causes strace to bind to that process and
start tracing it. For tracing our application startup, we are going to use this method.
To do this, we are going to execute the start.sh script in the background and then
run strace against the process ID of the start.sh script:
$ ./start.sh &
[1] 3353
By adding & to the end of the command line, we are telling the start script to run in
the background. The output provides us with the process ID of the running script,
3353 . However, in another window as the root user, we can use strace to trace this
process with the following command:
# strace -o /var/tmp/app.out -f -p 3353
Process 3353 attached
Process 3360 attached
The preceding command adds a few more options than just –p and the process ID.
We also add the –o /var/tmp/app.out arguments. This option will tell strace to
save the traced data to the output file /var/tmp/app.out . The earlier strace that
we ran provided quite a bit of output; by specifying that the data should be written
to a file, the data will be a bit more manageable to search.
The other new option we added is –f ; this argument tells strace to follow child
processes. Since the start script starts the application, the application itself is
considered a child process of the start script. In the preceding example we can see
that strace was attached to two processes. We can assume that the second process
received the process ID of 3360 , this is important to know, as we will need to
reference that process ID while looking through the trace output:
# less /var/tmp/app.out

# 10
# Understanding Linux User and Kernel Limits

# grep -ic cron /var/log/* | grep -v :0

# Understanding user limits
On Linux systems, there are limitations that every process is held to. These limits are
in place to prevent processes from utilizing too many system resources.
While these limits are enforced on every user, it is possible, however, to set different
limits per user. To check what limits are set on the vagrant user by default, we can
use the ulimit command:

$ ulimit -a
[root@ingress network-scripts]# ulimit -a
core file size          (blocks, -c) 0
data seg size           (kbytes, -d) unlimited
scheduling priority             (-e) 0
file size               (blocks, -f) unlimited
pending signals                 (-i) 15162
max locked memory       (kbytes, -l) 64
max memory size         (kbytes, -m) unlimited
open files                      (-n) 1024
pipe size            (512 bytes, -p) 8
POSIX message queues     (bytes, -q) 819200
real-time priority              (-r) 0
stack size              (kbytes, -s) 10240
cpu time               (seconds, -t) unlimited
max user processes              (-u) 15162
virtual memory          (kbytes, -v) unlimited
file locks                      (-x) unlimited


When we executed the ulimit command, we did so as the vagrant user. This is
important as when we run the ulimit command as any other user including root,
the output will be the limits of that user.
If we look at the output of the ulimit command, we can see that there are quite
a few limitations that can be set.

# The file size limit
Let's take a look and breakdown a few key limits:
file size (blocks, -f) unlimited

The first interesting item is the file size limit. This limit will restrict how large
a file the user can create. The current setting for the vagrant user is unlimited but
what would happen if we set this value to a smaller number?

We can do this by executing ulimit –f followed by the number of blocks to limit
the file to. For example, consider the following command line:

$ ulimit -f 10
After setting the value to 10 we can verify it took effect by running ulimit –f
again, but this time with no value:

$ ulimit -f
10

Now that our limit is set to 10 blocks, let's try to create a 500 MB file by using the
dd command:

$ dd if=/dev/zero of=/var/tmp/bigfile bs=1M count=500
File size limit exceeded

One nice thing about user limits on Linux is generally the errors provided are
self-explanatory. We can see from the preceding output that not only was the dd
command unable to create the file it received an error stating that the file, size
limit was exceeded.

The max user processes limit
Another interesting limit is the max processes limit:
max user processes
(-u) 3825
This limit prevents a user from having too many running processes at one time. This is
a very useful and interesting limitation as it can easily prevent a rogue application
from taking over a system.
It can also be a limitation that you will often encounter. This is especially true for
applications that launch many sub processes or threads. To see how this limitation
works, we can change our setting to 10 :
$ ulimit -u 10
$ ulimit -u
10
Like the file size limit, we can modify the process limit using the ulimit command.
This time, however, we use the -u flag. Each user limit has its own unique flag with
the ulimit command. We can see these flags in the output of ulimit –a , and of
course, each flag is referenced in the man page for ulimit .
Now that we have set our processes to be limited to 10 , we can see that limit
enforced by running a command:
$ man ulimit
man: fork failed: Resource temporarily unavailable
By simply being logged into the vagrant user through SSH, we are already utilizing
multiple processes. It will be quite easy to run into the limit of 10 processes as any
new command we run will put our login over the limitation.
From the preceding example we can see that when the man command was executed,
it was not able to start a child process and thus returned an error stating Resource
temporarily unavailable .

# The open files limit
The final interesting user limit that I want explore is the open files limit:
open files (-n) 1024

The open files limit will restrict a process from opening more than the defined
number of files. This limit can be used to prevent a process from opening too many
files at one time. This is something that can come in handy when preventing an
application from consuming too many of the system's resources.

Like the other limits, let's see what happens when we reduce this limit to a very
unreasonable number:

$ ulimit -n 2
$ ls

-bash: start_pipeline: pgrp pipe: Too many open files
ls: error while loading shared libraries: libselinux.so.1: cannot open
shared object file: Error 24

As with the other examples, we received an error, Too many open files , in this
case. However, this error looks quite familiar. If we were to look back at the error
received from our scheduled job we will see why.

IOError: [Errno 24] Too many open files: '/opt/myapp/
queue/1433955823.29_0.txt'

After setting our max number of open files to 2 , the ls command produced an
error; the error has the same exact error message our application received when
executed earlier.

Does this mean that our application is trying to open more files than our system is
configured to allow? That is a strong possibility.

# Changing user limits
Since we suspect the open files limit is preventing the application from executing,
we can set its limit to a higher value. However, this is not as simple as executing
ulimit –n ; the following output is what we get when it's executed:
$ ulimit -n
1024
$ ulimit -n 5000

-bash: ulimit: open files: cannot modify limit: Operation not permitted
$ ulimit -n 4096
$ ulimit -n
4096
By default, on our example system the highest the vagrant user is allowed to raise
the open files limitation to is 4096 . As we can see from the preceding error,
anything higher is denied; but like most things with Linux we can change this.

# The limits.conf file
The user limits that we have been using and modifying are part of Linux's PAM
system. PAM or Pluggable Authentication Modules is a system that provides a
modular authentication system.
For example, if our system was to utilize LDAP for authentication, the pam_ldap.
so library would be used to provide this functionality. However, since our system
uses local users for authentication, the pam_localuser.so library handles the user
authentication.
We can validate this if we read the /etc/pam.d/system-auth file:
$ cat /etc/pam.d/system-auth
#%PAM-1.0
# This file is auto-generated.
# User changes will be destroyed the next time authconfig is run.
auth required pam_env.so
auth sufficient pam_unix.so nullok try_first_pass
auth requisite pam_succeed_if.so uid >= 1000 quiet_success
auth required pam_deny.so
account required pam_unix.so
account sufficient pam_localuser.so
account sufficient pam_succeed_if.so uid < 1000 quiet
account required pam_permit.so
password
requisite
pam_pwquality.so try_first_pass local_users_
only retry=3 authtok_type=
password
sufficient
use_authtok pam_unix.so sha512 shadow nullok try_first_pass
password pam_deny.so

session optional pam_keyinit.so revoke
session required pam_limits.so
-session
optional
pam_systemd.so
session
[success=1 default=ignore] pam_succeed_if.so service in crond
quiet use_uid
session
required
pam_unix.so
If we look at the preceding example, we can see that pam_localuser.so is listed
with account as the first column:
account
sufficient
pam_localuser.so
This means the pam_localuser.so module is a sufficient module to allow an
account to be utilized, which essentially means that the user is able to log in if they
have a correct /etc/passwd and /etc/shadow entry.
session
required
pam_limits.so
If we look at the preceding line, we can see where user limits are enforced. This line
essentially tells the system that the pam_limits.so module is required for all user
sessions. This effectively ensures that the user limits, which the pam_limits.so
module identifies are enforced on each user session.
The configuration for this PAM module is located in /etc/security/limits.conf
and /etc/security/limits.d/ :
$ cat /etc/security/limits.conf
#This file sets the resource limits for the users logged in via PAM.
# - core - limits the core file size (KB)
# - data - max data size (KB)
# - fsize - maximum filesize (KB)
# - memlock - max locked-in-memory address space (KB)
# - nofile - max number of open files
# - rss - max resident set size (KB)
# - stack - max stack size (KB)
# - cpu - max CPU time (MIN)
# - nproc - max number of processes
# - as - address space limit (KB)
# - maxlogins - max number of logins for this user
# - maxsyslogins - max number of logins on the system
# - priority - the priority to run user process with

# - locks - max number of file locks the user can hold
# - sigpending - max number of pending signals
# - msgqueue - max memory used by POSIX message queues (bytes)
# - nice - max nice priority allowed to raise to values: [-20, 19]
# - rtprio - max realtime priority
#
#<domain>
<type> <item>
<value>
#* soft core 0
#* hard rss 10000
#@student hard nproc 20
#@faculty soft nproc 20
#@faculty hard nproc 50
#ftp hard nproc 0
#@student - maxlogins 4
#
When we read the limits.conf file, we can see quite a bit of useful information
about user limits.
Within this file, the available limitations are listed along with a description of what
that limitation enforces. For example, in the preceding command lines, we can see
the following for the number of open files limit:
#
- nofile - max number of open files
From this line we can see that if we want to change the number of open files
available to our user, we will need to use the nofile type. On top of listing what
each limitation does, the limits.conf file also contains examples of setting custom
limits for users and groups:
#ftp
hard
nproc
0
Given this example we can see what format we need to use to set the limit; but what
should we set the limitation too? If we look back at the error from our job, we can see
that the error listed a file in the /opt/myapp/queue directory:
IOError: [Errno 24] Too many open files: '/opt/myapp/
queue/1433955823.29_0.txt'

It is safe to say that the application is trying to open the files within this directory.
So, to determine how many files this process needs to have open, let's find out how
many files exist in this directory by using the following command line:
$ ls -la /opt/myapp/queue/ | wc -l
492304
The preceding command uses ls –la to list all of the files and directories within the
queue/ directory and redirects that output to wc –l . The wc command will count the
number of lines ( -l ) from the provided output, which essentially means that within
the queue/ directory, there are 492,304 files and/or directories.
Given the large number, we should set the number of open files limit to 500000 ,
enough to process the queue/ directory with a little extra just in case. We can do
this by appending the following line to the limits.conf file:
# vi /etc/security/limits.conf
After adding our line with vi , or another text editor, we can verify it is there with
the tail command:
$ tail /etc/security/limits.conf
#@student hard nproc 20
#@faculty soft nproc 20
#@faculty hard nproc 50
#ftp hard nproc 0
#@student - maxlogins 4
vagrant soft nofile 100000
vagrant hard nofile 500000
# End of file
Changing these settings does not mean our login shell instantly has a limit of 500000 .
Our logged in session still has a limitation of 4096 set.
$ ulimit -n
4096
We also still cannot increase it beyond that value.
$ ulimit -n 9000
-bash: ulimit: open files: cannot modify limit: Operation not permitted

In order for our change to take effect, we must log in to our user once again.
As we discussed earlier, these limitations are set by PAM, which is applied during
the login of our shell session. Since the limitations are set during login, we are still
being restricted by the previous values picked up when we last logged in.
To obtain the new limitations, we must log out and log back in (or spawn a new
login session). For our examples, we will log out of our shell and log back in.
$ ulimit -n
100000
$ ulimit -n 501000
-bash: ulimit: open files: cannot modify limit: Operation not permitted
$ ulimit -n 500000
$ ulimit -n
500000
If we look at the preceding command lines, we can see something quite interesting.
When we logged in this time, our number of files limitation was set to 100000 , which
just happens to be the same limit we set as the soft limit in the limits.conf file.
This happened because the soft limit is the limit set by default for each session.
The hard limit is the highest value above the soft limit that this user can set. We can
see this in action in the preceding example, as we were able to set the nofile limit
to 500000 but not 501000 .

# Future proofing the scheduled job
The reason we set the soft limit to 100000 was because we are planning for similar
scenarios in the future. With the soft limit set at 100000 , the cron job that runs this
scheduled job will be limited to 100,000 open files. However, since the hard limit is
set to 500000 , someone can then manually run the job with a higher limit set on their
login session.
As long as the number of files in the queue directory does not exceed 500,000, there
should no longer be a need for anyone to edit the /etc/security/limits.conf file.

# Kernel tunables
The Linux Kernel itself can set limitations on a system as well. These limits are
defined based on kernel parameters. Some of these parameters are static and cannot
be changed during runtime; while others can. When a kernel parameter can be
changed during runtime this is called a tunable parameter.
We can see both static and tunable kernel parameters and their current values by
using the sysctl command:
# sysctl -a | head
abi.vsyscall32 = 1
crypto.fips_enabled = 0

# Finding the kernel parameter for open files
Since we like performing tasks the hard way, we will try to identify the kernel
parameter that is potentially limiting us without searching for it on Google. The
first step to do this will be to search the sysctl output for the string file .
The reason we are searching for file is because we are hitting a limitation on the
number of files. While this may not provide the exact parameter we are trying to
identify, the search at least is going to get us started:
# sysctl -a | grep file
fs.file-max = 48582
fs.file-nr = 1088 0 48582
fs.xfs.filestream_centisecs = 3000

# sysctl fs.file-max
fs.file-max = 48582


$ # grep "Jun 26" /var/log/messages | cut -d\ sort -n | tail -30

# What happens when a Linux system runs out
of memory?
On Linux, memory is managed a bit differently from that on other operating
systems. When a system is running low on memory, the kernel has a process that is
designed to reclaim the used memory; this process is called out of memory killer
(oom-kill).
The oom-kill process is designed to kill processes that utilize a large amount of
memory in order to free this memory for critical system processes. We will cover
oom-kill in a bit, but first, we should understand how Linux defines out of memory.

# Investigating the filesystem being full
$ du -k / | sort -nk 1 | tail -25








