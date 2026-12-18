The cert.pem and privkey.pem files are pretty self-expanatory. TLS uses asymmetric encryption. One file contains the public key (or signature) and the other the private key used for signing the certificate.

Much of the confusion is around the chain.pem and fullchain.pem files. One of them is needed as the intermediate certificate. In most cases, chain.pem is installed as the intermediate certificate because the Internet Security Research Group is recognised as a trusted certificate authority by most Web browsers, and that authority verifies the TLS certificate was installed on my Web server by the owner of the domain mapped to the Web server.

Here's the thing to be aware of, though: The fullchain.pem file is used by organisations that act as a certificate authority and have the ability to install their own certificates on Web browsers they control.
This means, for example, than an organisation could intercept and decrypt all traffic on its corporate network, without users being aware of it, because there would be a valid TLS/SSL connection between the browser and the network monitoring device.

SSL and TLS certificates are contingent on the client(s) Web browsers storing the top-level public keys of 'trusted' Certificate Authorities (CAs), as a means to verify the public keys on the Web servers are valid. All other certificates granted by the signing authority are generated using the Certificate Authority's own certificate. The CA will have a method of ensuring each certificate chain they issue are mapped to the requestors' domains.

The other way it happens is an organisation might install self-signed certificates on the Web browsers it provisions to its employees. An organisation could also act as an intermediate authority to one of the public CAs.

----
## Certificate Signing Requests (CSRs)
The CSR is a certificate that must be signed by the owner of the domain in order to become a valid TLS/SSL certificate. This prevents others impersonating the organisation. Commonly I see this in the form of a vendor generating a CSR for the client organisation's domain. The client organisation, as the owner of the domain, must sign the CSR.

----
## Let's Encrypt Certificates
We can use Let's Encrypt. Essentially a request is sent to Let's Encrypt, using the Certbot command line utility, which provides a certificate request number.

Install Certbot:
```bash
#apt-get install certbot
```

Start the certificate request process:
```bash
certbot -d [domain] --manual --preferred-challenges http certonly
```

Certbot will then generate the token string, to be saved in a file to be uploaded to /.well-known/acme-challenge on the Web server.

After verifying the file exists on the Web server, Certbot will generate the .pem files for the certificate, the certificate chain and the private key in */etc/letsencrypt* directory on the local machine. I used the cp command to get these files into a directory from which they can be uploaded and installed on the Web server.

Let's Encrypt generates the key chain files. These files are uploaded to the Web server.

So, the difference between a chain.pem and a fullchain.pem file.

The chaim.pem file is essentially the 'bundle'.

A fullchain.pem file includes the certificate and the chain. This is only used where the server expects an entire certificate chain.

After the certificates have been added, the load balancers also need to update.
