# Export Fwknop server GPG public key
I suppose, you have already set up a GPG key for you Fwknop server. In order to configure the remote Fwknop client we are going to send it to our client.

First of all, you need to export your Fwknop server GPG public key.

Here is the key:

```
# gpg --list-key
/root/.gnupg/pubring.gpg
------------------------
pub   rsa2048 2016-07-02 [SC]
      6688E216181196491DCA2DAAF08FEB04C264032B
uid           [ultimate] Fwknop server <fwknop.server@jfwknop.com>
sub   rsa2048 2016-07-02 [E]
```

Then you can export it by issuing the following command:

```
gpg --armor --export "Fwknop server" > /root/fwknop.server.asc
```

You can send it by email, SSH, uploading it to a public key server or whatever mean you want.

# Setting up Fwknop client with JFwknop

Run JFwknop user interface.

First of all, create a new configuration by pressing Ctrl+N. This will reset all fields to their default value in case you have another configuration loaded. Use the wizard, from the toolbar **Wizard >> Easy setup**, to create a setup .

## Choose encryption mode

![Encryption mode](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_encryption.png)

First of all, the wizard ask you if you would like to use symetric (AES) or asymetric encryption (GPG). 
Let's choose the more secure method, and select **GnuPG**.
Click **Next** to continue.

## Choose GPG home directory

![GPG home directory](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_gpg_home_directory.png)

In order for the wizard to display your GPG keys, you have to browse for a place where they are stored.
Usually, GPG keys are stored in _~/.gnupg_, but I prefer to point to another place not to mix with other keys.
By default, JFwknop does not have its own GPG home directory created. By clicking on **Create GPG home directory**, JFwknop creates a GPG home directory in _~/.jfwknop/.gnupg_ that contains empty public and private keyrings. 
Click **Next** to continue.

## Select the GPG signer key id

![GPG signer id](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_gpg_signer_id.png)

Click on **Browse for signer GPG key ID**. Either you find an existing key in the table or you have to create a new one. Once this is done, fill in the **Passphrase** field in the wizard.
Click **Next** to continue.

## Select the GPG recipient key id

![GPG recipient id](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_gpg_recipient_id.png)

Click on **Browse for existing GPG recipient key id** to select Fwknop server key. If the Fwknop server GPG key is available in the table then you can select it. If not, click on **Import** and browse for it - the file you created at the beginning of this howto. The table should be updated accordingly, and then you can select the key.
Click **Next** to continue.

## Enable / Disable HMAC authentication

![HMAC](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_hmac.png)

You can create a random HMAC key, or leave it empty if you do not want to use this feature. The first option is the recommended one.
Click **Next** to continue.

## Configure remote access

![Access](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_access.png)

Usually users want the Fwknop server to grant them access to their SSH server

## Configure remote host IP address

![Remote host](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_remote_host.png)

At the end, fill in the IP address of the remote SPA server.
Click **Finish**.

## Tune
All fields should be filled in according to the wizard settings.
By default, JFwknop enables automatic IP resolution. In my case, I change the **IP address** in the General tab to use loopback interface since the server and client are hosted on the same machine

# Configure Fwknop server

We have finished setting up our configuration for the client, and we are able to send SPA packets to the server. However, they are rejected since we have to let the server know about these new settings. 

## Generate server files

First of all we have to create the server configuration files, to do that, click on **Tools >> Generate server files** in JFwknop toolbar with your configuration loaded.
Open a file manager and go to ~/.jfwknop directory.

You should see:
 * an __.asc file__: client public GPG key exported - This key must be imported into the fwknop server keyring and signed by the fwknop server GPG key
 * an __access.conf__ file. This file provides the client setup from the server point of view and will be added to /etc/fwknop/access.d/ directory

## Export files to Fwknop server

JFwknop has previously generated the required files. Now we need to push them to the remote Fwknop server.
You can still achieve this with JFwknop, by using the SSH export feature available from the toolbar (**Tools >> Export file to remote server**).

![JFwknop SSH sender](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/ssh_sender.png)

## Default setup for fwknopd

Ensure the following line is commented out in /etc/fwknopd/access.conf:

```
%include_folder /etc/fwknop/access.d
```
and create /etc/fwknopd/access.d directory if it does not exist.

## Update server configuration

Run the following script to automatically:
 * Import the Fwknop client GPG key into the Fwknop keyring
 * Sign the Fwknop client GPG key with the Fwknop server GPG key
 * Add the access.conf file to /etc/fwknopd/access.d/

```
# ./import_access_file access.conf
```

Here is the source code for the script
```
#!/bin/sh

accessFile=$1;

# Fetch GPG_REMOTE_ID in order to know the key to import into fwknop server keyring
gpgClientId=`awk '$1 == "'GPG_REMOTE_ID'" { print $2}' $accessFile`
# Fetch GPG_DECRYPT_ID in order to know which key is used by the fwknop server
gpgServerId=`awk '$1 == "'GPG_DECRYPT_ID'" { print $2}' $accessFile`

# Build gpg client id filename so that we can import it
remoteGpgKey="$gpgClientId.asc"


echo "Importing $remoteGpgKey into fwknop server keyring"
gpg --import $remoteGpgKey
echo "Signing $remoteGpgKey key with $gpgServerI"
gpg --default-key $gpgServerId --sign-key $gpgClientId

echo "Setting up access file"
cp $accessFile /etc/fwknop/access.d/;
chown root:root /etc/fwknop/access.d/*
chmod 600 /etc/fwknop/access.d/*
```

Edit __/etc/fwknop/access.d/access.conf__ and update the following line with the fwknop server GPG key passphrase

```
GPG_DECRYPT_PW                      __CHANGEME__
```

Restart fwknop-server /etc/init.d.fwknop-server restart

# Send SPA packet with JFwknop and enjoy
