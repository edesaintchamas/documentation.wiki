From [Pyd.io documentation](https://pyd.io/custom-variable-meta-fs-ldap-to-mount-users-homedirectory-into-pydio/)

Customization a variable on Pydio is a interested feature that helps you resolve some technical problems in installation and integration of Pydio in your organization. But the combination of Custom Variable and others plugins is complicated with typical user. In this ‘how-to’, I would like take an example that may helps you can easily understand Custom variable.  
The objective of this article is mount automatically user’s home directory in to Pydio each time user login and umount when he/she logout.  
The value of home directory is mapped from ldap  

## Create a workspace for mounting

We create a new workspace to content the user’s home directory in Pydio  
Create a folder for mounting. Be sure that this folder is empty (otherwise, the mount command will generate an error)  
For example:

`# mkdir /mnt/metafs`

set permission

`# chown www-data:www-data -R /mnt/metafs`

In Pydio, go to Globall Settings >> Workspaces >> Click “new workspace”  
Workspace Name: HomeDirectory  
*Note: specify the PATH of this workspace is folder you’ve created.  

