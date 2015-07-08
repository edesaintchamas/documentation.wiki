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

[[/Images/CV_wsp_metaFS.png]]

## Add meta.fs (FS mount) into this workspace

In Pydio, go to Globall Settings >> Workspaces >> >> Select “HomeDirectory” >> Click Edit
Then click on “Workspace Features” tab
In “Meta Plugin” drop down list, select FS Mount
In the Dialog:

– FS Type: default cifs
– SUDO: Yes
– RemotePath: MAP_USER_HOME_DIR (this value will be replaced in custom variable)
– Mount point: /mnt/metafs/AJXP_USER
– Mount Options: default
– Pass Password via … : Yes (recommended)
– User: blank
– Password: blank
– Session credentials: YES

*Note: Click on “Add Source”

[[/Images/CV_metafs_config.png]]

## Script for replacement

In Pydio folder, create a folder myCode

`# mkdir /usr/share/pydio/myCode`  
`# touch /usr/share/pydio/myCode/mapUserHome.php`  
`# chown www-data:www-data -R /usr/share/pydio/myCode`

And another code test

<code lang="php">
<?php

function hello($text) {
  return 'Hello ' . $text;
}

print hello('world');

?>
</code>