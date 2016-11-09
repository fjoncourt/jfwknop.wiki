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

First of all, the wizard ask you if you would like to use symetric (AES) or asymetric encryption (GPG). 
Let's choose the more secure method, and select **GPG**.
Click **Next** to continue.

## Choose GPG home directory

In order for the wizard to display your GPG keys, you have to browse for a place where they are stored.
Usually, GPG keys are stored in ~/.gnupg, but I prefer to point to another place not to mix with other keys.
By default, JFwknop does not have its own GPG home directory created. By clicking on **Create GPG home directory**, JFwknop created a GPG home directory in ~/.jfwknop/.gnupg that contains empty public and private keyrings. 

## Select the GPG signer key id

Now you have to select the key used to sign SPA packets. Click on "Browse for GPG signer key ID". Either you find an existing key in the table or you have to create a new one. Once this is done, fill in the passphrase field in the wizard.

## Select the GPG recipient key id

Let's browse for the fwknop server GPG key int the following screen. If the fwknop server GPG key is available in the table then you can select it. If not, click on "import" and browse for it as an armored file. The table should be updated with the fwknop server key so can select it.

## Enable / Disable HMAC authentication

In the HMAC screen you can create a random HMAC key, or leave it empty if you do not want to use this feature. The first option is the recommended one.

## Configure remote access

## Configure remote host IP address

At the end, fill in the IP address of the remote SPA server. Let's say "127.0.0.1" in my example. and click finish

As I am testing on this on my local network and I have more than one network interfaces on my computer, I update the IP address field in the General tab to select the loopback interface.