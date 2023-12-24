# zeljko_cnt_myssh wiki
## Why this Name?
- `zeljko`: reference to my firstname
- `cnt`: short for container
- `myssh`: reference to the container running a ssh-daemon
- `_`: over-using underscores everwhere

## What is the aim?
ZEDEDA Cloud provides Cloud configuration options for Containers.

These consist of:
- Making Variables available at entry point
- Writing files into container

This Page and the application-container should be understood as ...:
- ...an Illustration of the functionality ZEDEDA Cloud provides
- ...an example application for how to basically do it
- ...an example application on how to verify that correct functionality is given

## Required Infrastructure for test with EVE-OS
### ZEDEDA Cloud
access to an ZEDEDA Cloud enterprise to manage edge-infrastructure
### edge-node
EVE-OS Edge-Node onboarded to a ZEDEDA Cloud controller 
### datastore
correctly set up Container-Datastore
### edge-app-image
an configured edge-app-image linked to the Datastore
### egde-app
Marketplace app in which...:
- ... edge-app-image from datastore is used as HDD
- ... cloud configuration is set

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

