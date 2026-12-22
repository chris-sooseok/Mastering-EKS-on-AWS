source: [https://www.youtube.com/watch?v=T4Df5_cojAs](https://www.youtube.com/watch?v=T4Df5_cojAs)

# Prerequisites

1.  Any message encrypted with Bob's public key can only be decrypted with Bob's private key.
2.  Anyone with access to Alice's public key can verify that a message (certificate) could only have been created by someone (Alice) with access to Alice's private key.

# How does a client know to trust a service?

![](images/Screenshot-2026-12-10-at-1.10.46-PM.png)

*   Because your browser already has Google CA's public key, it can verify whether the site's certificate is really created by Google CA.
*   Because the new secret created by your browser and encrypted by Youtube's public key can be only decrypted with Youtube's private key, no one in the network can acquire that secret.


# How a certificate is signed?

![](images/Screenshot-2026-12-10-at-1.10.13-PM.png)

*   Browser and OS vernders are shipped with their root stores, containing major Root CAs' public keys, such as Google CA. Thus, your browser and OS already know Root CA's public key, and use them to verify public site's certificates.


# Self-signed certificate

![](images/Screenshot-2026-12-10-at-1.11.12-PM.png)