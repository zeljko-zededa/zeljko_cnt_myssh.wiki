# Expectations
## We expect:
- That the Variables ENV1, ENV2 and ENV3 reach the entrypoint of the container
- That the file `zededa_injected_file.txt` is written that was specified in the cloud configuration in ZEDEDA Cloud

## We further expect:
- That the Variables that reached the entrypoint were printed to stdout as this is defined in the `entrypoint.sh`
- That the Variables that reached the entrypoint were also printed to a file `zededa_environment_variables.txt` as this is also defined in the `entrypoint.sh`

# Conclusion
- Somewhere a file "zededa_injected_file.txt" must have been written.
- Something must have recorded the printf commands when the entrypoint.sh was called and printed the Variables to stdout
- Somewhere must be a file named `zededa_environment_variables.txt` which holds the variables

Both Files must have the correct content
## zededa_injected_file.txt
```console
# cat /zededa_injected_file.txt
line 1 example: Zededa cloud configuration
line 2 text text test
line 3
line 4 this is a file base64-encoded with some linefeeds 


line 7 above 2empty lines
line 8 END of File
```
## zededa_environment_variables.txt
```console
# cat /zededa_environment_variables.txt
ENV1 is: my_zededa_value_1
ENV2 is: my_zededa_value_2
ENV3 is: my_zededa_value_2
```
***


# Verify via simple ssh-check
In this example EVE-OS will forward port 50024 to port 22 of the container.

This was specified in the inbound rules of the environment section of the edge-app configuration in ZEDEDA Cloud
![image](https://github.com/zeljko-zededa/zeljko_cnt_myssh/assets/141156025/ee3607c0-227a-4952-8274-561ec69e1357)

## connect via ssh to container
The Ubuntu-container-application shows below `motd` when entering the container and provides a prompt `$`
```console
$ ssh zededa@192.168.178.19 -p 50024
zededa@192.168.178.19's password:
Welcome to Ubuntu 23.10 (GNU/Linux 6.1.38-linuxkit-3e39cb4a2fc4 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

$
```
## Verify existence of the expected files
### find zededa_injected_file.txt
```console
$ find / -name zededa_injected_file.txt
/zededa_injected_file.txt

$ ls -1 /zededa*
/zededa_injected_file.txt

$ cat /zededa_injected_file.txt
line 1 example: Zededa cloud configuration
line 2 text text test
line 3
line 4 this is a file base64-encoded with some linefeeds 


line 7 above 2empty lines
line 8 END of File
```
### find zededa_environment_variables.txt
```console
$ find / -name zededa_environment_variables.txt
/zededa_environment_variables.txt

$ ls -1 /zededa_environment_variables.txt
/zededa_environment_variables.txt

$ cat /zededa_environment_variables.txt
ENV1 is: my_zededa_value_1
ENV2 is: my_zededa_value_2
ENV3 is: my_zededa_value_2
```

Printing the files(`via` cat or `less` etc.) and ensure the show the expected content.
If either one of the files is missing or shows an unexpected content than something did not work as expected and situation can or should be investigated in more depth(see below instructions)
***


# Verify via eve-os console
## connect to EVE-OS(edge-node)
There are mainly two ways to connect to EVE-OS. Both use a ssh-client.
- enable edgeview and use ssh-client though edgeview tunnel
- enable ssh in debug options of the edge-node and connect via ssh-client to direct IP-Address of EVE-OS

## list app consoles 
Once a Application is running on EVE-OS we can see if the running application is connected to internal console.

We can list the app-consoles via command `eve list-app-consoles` and filter via grep for prime consoles
```console
# eve list-app-consoles | grep prime.cons
22380   fe9c6e97-528e-41ef-8cdb-841a1b3eca35    VM              fe9c6e97-528e-41ef-8cdb-841a1b3eca35.1.1/prime-cons
```
## attach to the console
The command `eve attach-app-console` allows to enter the Virtual Machine which Hosts the container
```console
# eve attach-app-console fe9c6e97-528e-41ef-8cdb-841a1b3eca35.1.1/prime-cons
[06:29:32.867] tio v1.37
[06:29:32.867] Press ctrl-t q to quit
[06:29:32.867] Connected

~ #
```
## once the VM is entered

Once the VM is entered it is possible to see the infrastructure provided to the container.

The environment variables for the entrypoint should be visible in file `/mnt/environment`
```console
# cat /mnt/environment
export WORKDIR="/"
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
export ENV2="my_zededa_value_2"
export ENV3="my_zededa_value_3"
export ENV1="my_zededa_value_1"
```
The content of the file shows that ENV1, ENV2 and ENV3 are present with the values we have passed via the cloud configuration in ZEDEDA Cloud

## Inspecting the Container Filesystem

the rootfs of the container can directly be accessed at `/mnt/rootfs`
```console
# ls /mnt/rootfs/zededa*
/mnt/rootfs/zededa_environment_variables.txt
/mnt/rootfs/zededa_injected_file.txt
```
## Entering container application
The container can be entered(similar to "docker exec it")

```console
# eve-enter-container
groups: cannot find name for group ID 11
To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

root@fe9c6e97-528e-41ef-8cdb-841a1b3eca35:/#
```
again show the files
```console
root@fe9c6e97-528e-41ef-8cdb-841a1b3eca35:/# ls -1 zededa*
zededa_environment_variables.txt
zededa_injected_file.txt
```