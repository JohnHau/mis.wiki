
https://www3.ntu.edu.sg/home/ehchua/programming/

HTTP Security
A secure system shall provide the following assurances:

Authentication: "The person is who he says he is." This is usually carried out via "username and password". Other techniques include smart card and biometrics (retina scan, voice recognition, or fingerprints verification).
Message Confidentiality: The message is encrypted. Eavesdroppers or network snifter can not recover the plaintext from ciphertext.
Message Integrity:  The message was not tempered with during transmission (e.g., man-in-the-middle attack).
Non-repudiation: The sender cannot deny he has sent the message.
HTTP supports two user authentication schemes: Basic Access Authentication and Digest Access Authentication. Basic Access Authentication is neither safe nor secure, as the username/password is sent in cleartext. Digest Access Authentication scheme is better. In the digest scheme, password is not sent, instead a digest of password is sent. Eavesdroppers cannot recover the password from the digest intercepted. Furthermore, a server's nounce is used to deter replay attack, as the digest value taken with the server's nounce is valid only for that particular session. The digest scheme, however, does not ensure message confidentiality, message integrity and non-repudiation.

Secure Socket Layout (SSL) is probably the best answer to HTTP security. This chapter briefly touches the SSL. SSL is an advanced topic, which cannot be covered in one chapter and deserves a book by itself.

Introduction to SSL/TLS
Secure Socket Layer (SSL), also known as Transfer Layer Security (TLS), is a security protocol that implements three cryptographic assurances: user authentication, message confidentiality and message integrity. SSL/TLS uses public key cryptography for authentication and exchange of a shared secret session key. It then uses secret session key to encrypt the messages to assure confidentiality. It also uses message digest to assure message integrity.

SSL/TLS does not assure non-repudiation. It is because SSL/TLS uses secret key cryptography for message exchange, which cannot assure non-repudiation. It is because the secret key is shared by both parties. Consequently, both parties can produce the ciphertext and you cannot pin-point who actually sent the message.

SSL/TLS is meant for client-server communication and not for peer-to-peer network. SSL/TLS is usually run below the HTTP and on top of TCP/IP for secure exchange between an HTTP server and HTTP client. SSL/TLS can also be used for other application protocols, such as FTP, SMTP and VPN.

SSL was developed by Netscape. The original SSL version 2 (SSLv2) specification was released in 1994, and deployed on Netscape Navigator v1.1 in March 1995. Netscape released SSL version 3 (SSLv3) in late 1995 to plug the security holes in SSLv2.

In May 1996, IETF (Internet Engineering Task Force) formed a Transport Layer Security (TLS) committee for standardize the SSL. IETF published the TLS version 1 (TLSv1) as RFC 2246 in 1999. TLSv1 is based on SSLv3, which is often regarded as SSLv3.1.

Installing & Configuring HTTP with SSL (HTTPS)
[TODO]

![image](https://user-images.githubusercontent.com/43105907/160974470-803205b7-f544-4170-80a3-2b0dd959b13a.png)

![image](https://user-images.githubusercontent.com/43105907/160974510-68a0f1bd-494c-4651-8bbe-c45e717d376f.png)

![image](https://user-images.githubusercontent.com/43105907/160974547-baebe93b-28c5-476a-9c0f-1d7222ff1d9f.png)

![image](https://user-images.githubusercontent.com/43105907/160974607-cee8987c-007c-41fa-8d0e-ca1b4ba10805.png)

![image](https://user-images.githubusercontent.com/43105907/160974671-4efc45b6-4c52-4331-90ff-7812a408bc74.png)

![image](https://user-images.githubusercontent.com/43105907/160974699-fb32faab-5472-408e-b060-99a5f344affd.png)

![image](https://user-images.githubusercontent.com/43105907/160974730-c67c66a2-54a3-4a73-8045-3613b9044c72.png)

![image](https://user-images.githubusercontent.com/43105907/160974761-6a1e0c47-470c-49a6-bc7e-3ee7884ed67c.png)

![image](https://user-images.githubusercontent.com/43105907/160974797-6d9f92b0-cc92-48f7-93f2-a80e91106f3e.png)

![image](https://user-images.githubusercontent.com/43105907/160974847-2255b86a-7bf9-45dd-b964-c1a54c6d4bfc.png)

![image](https://user-images.githubusercontent.com/43105907/160974906-0f50914f-e86d-493b-85d9-599f0595edba.png)

![image](https://user-images.githubusercontent.com/43105907/160974932-6f969aec-f537-4b7b-9a70-5272ac90d40c.png)

![image](https://user-images.githubusercontent.com/43105907/160974963-9cc6b830-4eb1-489d-8e6e-079cd9605cca.png)

![image](https://user-images.githubusercontent.com/43105907/160974993-1bcf64c2-7cd6-4244-a4f7-23177946e668.png)

![image](https://user-images.githubusercontent.com/43105907/160975021-5ef80d24-d883-4632-adfd-52e2c384b03d.png)

![image](https://user-images.githubusercontent.com/43105907/160975054-c8db3f3c-9921-4059-a49e-b8f67ebc813d.png)

![image](https://user-images.githubusercontent.com/43105907/160975095-a3716ab6-efdf-44d2-99af-758c077b26da.png)

![image](https://user-images.githubusercontent.com/43105907/160975126-10b45f6c-ef92-405f-b52e-c8eaa6d3f1f3.png)

![image](https://user-images.githubusercontent.com/43105907/160975152-e3f370e2-bc2d-4002-9353-297fa05c51d0.png)

![image](https://user-images.githubusercontent.com/43105907/160975185-e64dc88b-5d44-418b-a941-c27973b3fdcd.png)

![image](https://user-images.githubusercontent.com/43105907/160975221-2869440a-a051-4e02-91cc-6d53f5cfda03.png)

REFERENCES & RESOURCES
RFC 1945 "Hypertext Transfer Protocol HTTP/1.0", 1996.
RFC 2616 "Hypertext Transfer Protocol HTTP/1.1", 1999.
RFC 2617 "HTTP Authentication: Basic and Digest Access Authentication", 1999.
RFC 1321 "The MD5 Message Digest Algorithm", 1992.
RFC 2630 "Cryptographic Message Syntax", 1999.
"How SSL works" @ http://developer.netscape.com/tech/security/ssl/howitworks.html.
[SSLv3] Freier A., Karlton P., and Kocher P., "The SSL Protocol v3.0", Netscape, 1996, @ http://www.netscape.com/eng/ssl3/draft302.txt.
[SSLv2] Hickman K. E. B., "The SSL Protocol v2", Netscape, 1995 @ http://www.netscape.com/eng/security/SSL_2.html.
RFC 2246 "The TLS Protocol v1.0", T. Dierks and C. Allen, 1999.
OpenSSL project @ www.openssl.org
Mod_SSL project @ www.modssl.org
ITU Recommendation X.509 "The Directory - Authentication Framework", 1988.
Stallings W., "Cryptography and Network Security, Principles and Practices", 3rd eds, Prentice Hall, 2003.
Rescorla E., "SSL and TLS, Designing and Building Secure Systems", Addison Wesley, 2001.
Hahate A., "Cryptography and Network Security", McGraw Hill, 2003.
Wagner, D., and Schneier, B., "Analysis of the SSL 3.0 protocol", 1997.
Kalikski B. S., "A Layman's Guide to a Subset of ASN.1, BER, and DER", Technical Note, RSA Laboratories, 1993.
"RSA Crytography Standard Version 2.1", RSA Laboratories, 2001.
Stephen T. A., "SSL & TLS Essentials: Securing the Web", John Wiley & Sons, 2000.
Sigle R., "Building a Secure RedHat Apache Server HOWTO", Linux Documentation Project, 2001.
Mel H. X., and Baker D., "Cryptography Decrypted", Addison Wesley, 2001.
