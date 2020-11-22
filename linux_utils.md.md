### sed
Find and replace text within a file using sed command
`sed -i 's/old-text/new-text/g' input.txt`
The s is the substitute command of sed for find and replace. It tells sed to find all occurrences of ‘old-text’ and replace with ‘new-text’ in a file named input.txt
`sed 's/word1/word2/g' input.file > output.file`
make new file from input.file by replacing word1 to word2

### rsync
[source](https://www.linuxtechi.com/rsync-command-examples-linux/)

Some of the commonly used options in rsync command are listed below:

* -v, –verbose                             Verbose output
* -q, –quiet                                  suppress message output
* -a, –archive                              archive files and directory while synchronizing ( -a equal to following options -rlptgoD)
* -r, –recursive                           sync files and directories recursively
* -b, –backup                              take the backup during synchronization
* -u, –update                              don’t copy the files from source to destination if destination files are newer
* -l, –links                                   copy symlinks as symlinks during the sync
* -n, –dry-run                             perform a trial run without synchronization
* -e, –rsh=COMMAND            mention the remote shell to use in rsync
* -z, –compress                          compress file data during the transfer
* -h, –human-readable            display the output numbers in a human-readable format
* --progress                                 show the sync progress during transfer

Note : In rsync command -a option is used for archiving during the copy or sync and apart from archiving -a option is also used for followings:

* recursively copy files and directory
* copy symlinks as symlinks
* preserve permissions
* preserve group
* preserve modification time
* preserve ownership

example:
```
[root@gateway ~]# rsync -zarvh --progress /home/pkumar/techi root@192.168.1.29:/opt
root@192.168.1.29's password:
…………………………………………………………
techi/OTRS/
techi/OTRS/Database-Selection-OTRS-Installation-CentOS7.jpg
techi/OTRS/Install-OTRS-Accept-License.png
techi/OTRS/Install-OTRS-CentOS7-RHEL7.jpg
techi/OTRS/mysql-secure-installation-centos7-part2.jpg

sent 34.85M bytes  received 2.65K bytes  6.34M bytes/sec
total size is 37.77M  speedup is 1.08
……………………………………………………………
[root@gateway ~]#
```

### Netcat
Sending TCP/UDP packets using Netcat
[source](https://help.ubidots.com/en/articles/937233-sending-tcp-udp-packets-using-netcat)
##### Syntax
```
nc [-options] hostname port[s] [ports]
nc -l -p port [-options] [hostname] [port]
```

Basic parameters
* -l:  set the "listen" mode, waits for the incoming connections.
* -p: local port
* -u: set the UDP mode

With Netcat your PC can be converted in a server, you want to begin as a server that listens at port 2399:

```
$ nc -l 2399
```
In addition, we can use the server to connect to the port (2399) recently opened, from the client side:
```
$ nc localhost 2399
```
With the connection established you are now able to write to the server from the client:
```
$ nc localhost 2399
Hello Server
```
In the terminal where the server is running, your text files will appear seamlessly.

### du
du -sh /var - folder size