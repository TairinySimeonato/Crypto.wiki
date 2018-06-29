# Asynchronous Encryption: Public/Private Keys

* In this type of encryption, we use PRIVATE and PUBLIC keys that can encrypt and decrypt information. 

* The keys are formed by a large sequence of characters, however they are not identical (that's why it is called asynchronous or asymmetric encryption). 

* The pair contain a key that can be shared with anyone (public key) and a secret or private key value. 

* Any of the keys can be used to encrypt data and the remaining one can be use to decrypt. 

* It is largely used to establish a secure connection over an insecure network or to validate a digital signature.

* To increase the strength of a key, the key size should increase as well, however it will decrease the performance.  

* A public key is available to anyone and can be passed over the internet. The second private key is a secret that only the owner should know.

* SSH protocol uses this type of encryption.

# Generating a SSH key

Open a terminal on your computer and enter the following:

```
ssh-keygen -t rsa -C "email_here@example.com"
```

Then, you will see:

```
Generating public/private rsa key pair.
Enter file in which to save the key (/home/mycomputer/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/mycomputer/.ssh/id_rsa.
Your public key has been saved in /home/mycomputer/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:<characteres here> email_here@example.com
The key's randomart image is:
+---[RSA 2048]----+
|      .o*        |
|       *    .    |
|      ++   +   . |
|       ***    = .|
|o+ .+* *  ..o.*.=|
|o+.**.* +o  .* +=|
+----[SHA256]-----+

```

So now, we have the public and secret keys stored at the.ssh folder in our computer. 


# Example of a public key


```
-----BEGIN PGP SIGNATURE----- en

iQIzBAEBCAAdFiEEpC0ZCsr2oxuS039vT6ZTMgj15LcFAlsPBPEACgkQT6ZTMgj1
5LcVHhAAvcC+/eqGV2S79jNqmDt379KffN5dc2WKsOZiDxxroActyOINDnySsQiX
FzrAn+cUM6wJn8sx+ZYcnK7WLi1EHWpigRIn5dQcyHSqm+yPFvZZmxuBuH1W1GPU
545gkymk1ubJHp8M3Q1JZI3mVCLd0tYWtjBiF8mddxBkUc+vCMWVgTJkAVhybu0d
a2fPfl8M0sgwHtZgagHnEBEWKy7Bi2HHdyB4tc5RkCgysWgzZK9YIlIBq7OykUVq
CPl/NdqGwgqZwkDZM0FKkroxgEWIW8Hw3Oid0ccAC5Y5CktbgZQBNx3uRJlHvaOm
iIZmRWYh53Jt2XdCPCNrJTU3DU7044zZQCX5Et1mt23Fc1usdwW3ViSxP9qyM+ge
/M8UXa1hOdgSa5vUZ/nJPPnJwVtgTb4AOYh+eu28q/v7B3/65sc6VTERR3J2mIbr
zLRvn3apcb3IkkYVowym7kqFJF4J9qMmk1quQTQvlY3Db/dI41kLyc6kA2rt9gMd
PY3+6f4fHsebaSXV4jTCaJL4v1MdD2jqtfqoZv/G720sfv5ZwD+VreeC8VRFZHtd
OH2USykMCpUelP4OKreEDFe4SnN//67vr3pYF4zS3UbDLTPcvUShJttvXmPZs9Eu
AkKbz16uUAvvse/bGu1jawswUFTxcxMIqOZSiLucAn0QCBsjR3A=
=APa7
-----END PGP SIGNATURE-----
```



# Resources

* https://bjo rnjohansen.no/encrypt-file-using-ssh-key
* https://en.wikipedia.org/wiki/Public-key_cryptography#Examples
* https://searchsecurity.techtarget.com/definition/asymmetric-cryptography
* https://confluence.atlassian.com/bitbucketserver/creating-ssh-keys-776639788.html