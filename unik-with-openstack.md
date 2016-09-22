# Running OSv unikernel on OpenStack
This tutorial walks you through steps needed to run a simple Java application on the OpenStack using [UniK](https://github.com/emc-advanced-dev/unik) tool.

## Prerequisites
- OpenStack Liberty or Mitaka user credentials. Login to the OpenStack dashboard and navigate to Project->Access & Security->API Access->Download OpenStack RC File v2.0. A text file will be downloaded with all the information you need to connect UniK to the OpenStack.
- installed UniK (with OpenStack support)

If you don't have any OpenStack installation available, you can follow [[this|packstack-tutorial]] tutorial to setup OpenStack environment inside Virtualbox VM on your own PC.

## Steps
1. Register OpenStack provider with UniK
2. Download Java application
3. Build image and upload it to the OpenStack
4. Run image

### Register OpenStack provider with UniK
Add OpenStack credentials to $HOME/.unik/daemon-config.yaml:
```yaml
providers:
   ...
   openstack:
    - name: packstack-mitaka
      username: internal
      password: pass
      auth_url: http://192.168.0.26:5000/v2.0
      tenant_id: bcf40882a3804c768393eab35f212ed1
      tenant_name: internal
      project_name: internal
      region_name: RegionOne
```
NOTE: You can also add only
```yaml
providers:
   ...
   openstack:
    - name: packstack-mitaka      
```
and then `source` your OpenStack RC credentials in a terminal where you run UniK daemon.

### Download Java application
Download Java source files here

