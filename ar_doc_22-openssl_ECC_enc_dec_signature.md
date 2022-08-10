Useful openssl commands to view certificate content
Table of Contents	
[View the content of Private Key](https://www.golinuxcloud.com/openssl-view-certificate/#View_the_content_of_Private_Key)
[View the content of CSR (Certificate Signing Request)](https://www.golinuxcloud.com/openssl-view-certificate/#View_the_content_of_CSR_Certificate_Signing_Request)
[View the content of CA certificate](https://www.golinuxcloud.com/openssl-view-certificate/#View_the_content_of_CA_certificate)
[View the content of signed Certificate](https://www.golinuxcloud.com/openssl-view-certificate/#View_the_content_of_signed_Certificate)
[Conclusion](https://www.golinuxcloud.com/openssl-view-certificate/#Conclusion)
In this tutorial I will share openssl commands to view the content of different types of certificates such as

Certificate Signing Request (CSR)
Subject Alternative Name (SAN) certificate
server or client certificate
Certificate Authority (CA)
 

View the content of Private Key
We generate a private key with des3 encryption using following command which will prompt for passphrase:


~]# openssl genrsa -des3 -out ca.key 4096
To view the content of this private key we will use following syntax:

~]# openssl rsa -noout -text -in <PRIVATE_KEY>
So in our case the command would be:

~]# openssl rsa -noout -text -in ca.key
Sample output from my terminal (output is trimmed):

![image](https://user-images.githubusercontent.com/43105907/183842481-3ea7aa22-ded1-4368-8e85-266400486d60.png)



View the content of CSR (Certificate Signing Request)
We can use the following command to generate a CSR using the key we created in the previous example:

 ~]# openssl req -new -key ca.key -out client.csr
Syntax to view the content of this CSR:

~]# openssl req -noout -text -in <CSR_FILE>
Sample output from my terminal:


![image](https://user-images.githubusercontent.com/43105907/183842693-1b2b1a9f-2412-4990-8587-1a6da8da3488.png)


View the content of CA certificate
We can use our existing key to generate CA certificate, here ca.cert.pem is the CA certificate file:

 ~]# openssl req -new -x509 -days 365 -key ca.key -out ca.cert.pem
To view the content of CA certificate we will use following syntax:

 ~]# openssl x509 -noout -text -in <CA_CERTIFICATE>
Sample output from my terminal (output is trimmed):

![image](https://user-images.githubusercontent.com/43105907/183842963-f690bcec-29d8-4d01-b755-351659d370c2.png)





View the content of signed Certificate
We can create a server or client certificate using following command using the key, CSR and CA certificate which we have created in this tutorial. Here server.crt is our final signed certificate

~]# openssl x509 -req -days 365 -in client.csr -CA ca.cert.pem -CAkey ca.key -CAcreateserial -out server.crt
To view the content of similar certificate we can use following syntax:

~]# openssl x509 -noout -text -in <CERTIFICATE>
Sample output from my server (output is trimmed):


![image](https://user-images.githubusercontent.com/43105907/183843932-f8a61e0d-de65-4964-ace0-aba0ea8d8802.png)


You can use the same command to view SAN (Subject Alternative Name) certificate as well.


Conclusion
In this tutorial we learned about openssl commands which can be used to view the content of different kinds of certificates. I have kept the tutorial short and crisp keeping to the point, you may check other articles on openssl in the left sidebar to understand how we can create different kinds of certificates using openssl.






























