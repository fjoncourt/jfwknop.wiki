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

Then, you can send it by email, SSH, uploding it to a public key server or whatever mean you want.

# Setting up Fwknop client with JFwknop

Run JFwknop user interface.

First of all create a new configuration by pressing Ctrl+N. This will reset all fields to their default value in case you have another configuration loaded. Then, you can use the wizard to create a setup from the toolbar **Wizard >> Easy setup**.

## Choose encryption mode

![Encryption mode](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_encryption.png)

First of all, the wizard ask you if you would like to use symetric (AES) or asymetric encryption (GPG). 
Let's choose the more secure method, and select **GPG**.
Click **Next** to continue.

## Choose GPG home directory

![GPG home directory](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_gpg_home_directory.png)

In order for the wizard to display your GPG keys, you have to browse for a place where they are stored.
Usually, GPG keys are stored in _~/.gnupg_, but I prefer to point to another place not to mix with other keys.
By default, JFwknop does not have its own GPG home directory created. By clicking on **Create GPG home directory**, JFwknop created a GPG home directory in _~/.jfwknop/.gnupg_ that contains empty public and private keyrings. 
Click **Next** to continue.

## Select the GPG signer key id

![GPG signer id](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_gpg_signer_id.png)

Click on **Browse for signer GPG key ID**. Either you find an existing key in the table or you have to create a new one. Once this is done, fill in the **Passphrase** field in the wizard.
Click **Next** to continue.

## Select the GPG recipient key id

![GPG recipient id](https://github.com/fjoncourt/jfwknop/blob/wiki/screenshots/wizard_gpg_recipient_id.png)

Click on **Browse for recipient GPG key id** to select Fwknop server key. If the Fwknop server GPG key is available in the table then you can select it. If not, click on **Import** and browse for it - the file with created at the beginning of this howto. The table should be updated accordingly, and you can select it.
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

At the end, fill in the IP address of the remote SPA server. Let's say "127.0.0.1" in my example. and click finish

As I am testing on this on my local network and I have more than one network interfaces on my computer, I update the IP address field in the General tab to select the loopback interface.