# zeljko_cnt_myssh wiki General
## Why this Name?
- `zeljko`: reference to my firstname
- `cnt`: short for container
- `myssh`: reference to the container running a ssh-daemon
- `_`: over-using underscores everwhere

# What is the aim?
ZEDEDA Cloud provides Cloud configuration options for Containers.

These consist of:
- Making Variables available at entry point
- Writing files into container

This Page and the application-container should be understood as ...:
- ...an Illustration of the functionality ZEDEDA Cloud provides
- ...an example application for how to basically do it
- ...an example application on how to verify that correct functionality is given

# Required Infrastructure for test with EVE-OS
## ZEDEDA Cloud
access to an ZEDEDA Cloud enterprise to manage edge-infrastructure
## edge-node
EVE-OS Edge-Node onboarded to a ZEDEDA Cloud controller 
## datastore
correctly set up Container-Datastore
## edge-app-image
an configured edge-app-image linked to the Datastore
## egde-app
Marketplace app in which...:
- ... edge-app-image from datastore is used as HDD
- ... cloud configuration is set

# Usage
## Usage ZEDEDA Cloud
Intended to be used from within ZEDEDA Cloud.
- Create a Marketplace Application(Edge-App)
- Provide a cloud configuration to Edge-App
- Deploy an Edge-App-Instance to an Edge-Node
- Connect to Container and verify that deployment correct

## Example for Zededa cloud configuration
```console
#cloud-config
runcmd:
  - ENV1=my_zededa_value_1
  - ENV2=my_zededa_value_2
  - ENV3=my_zededa_value_3
write_files:
  - path: /zededa_injected_file.txt
    permissions: '0644'
    encoding: b64
    content:  dGhpcyBpcyBhIGxvbmdlciBmaWxlIGJhc2U2NCBlbmNvZGVkIHdpdGggc29tZSBsaW5lZmVlZHMgYW5kIHNvIG9uCgoKCmFib3ZlIHRocmVlIGxpbmVmZWVkcwoK
``` 

## above cloud configuration should:
- make the Variables ENV1,ENV2 and ENV3 available at entrypoint.
- write file /zededa_injected_file.txt

## ENTRYPOINT
The Dockerfile defines the following for the ENTRYPOINT
```console
ENTRYPOINT ["/bin/bash", "-c", "/usr/local/bin/entrypoint.sh ${ENV1} ${ENV2} ${ENV3}"]
```
The Variables defined in the Cloud Configuration correspond to the Variable-names in the ENTRYPOINT and will be handed to `entrypoint.sh`
- `${ENV1}` will reach `entrypoint.sh` as `"${1}"` 
- `${ENV2}` will reach `entrypoint.sh` as `"${2}"` 
- `${ENV3}` will reach `entrypoint.sh` as `"${3}"` 

The `entrypoint.sh` will take the variables and write it into a file.
```console
3 my_outfile=zededa-environment-variables.txt
4 echo "${1}" >> $my_outfile
5 echo "${2}" >> $my_outfile
6 echo "${3}" >> $my_outfile
```
# sshd
The `entrypoint.sh` will start `sshd` as Dameon and wait for connections.
```console
7 /usr/sbin/sshd -D
```
