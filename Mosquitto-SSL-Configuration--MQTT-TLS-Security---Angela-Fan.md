n this tutorial we will configure the mosquitto MQTT broker to use TLS security.

We will be using openssl to create our own Certificate authority (CA), Server keys and certificates.

We will also test the broker by using the Paho Python client to connect to the broker using a SSL connection.

You should have a basic understanding of PKI, certificates and keys before proceeding. See SSL and SSL Certificates Explained

The steps covered here will create an encrypted connection between the MQTT broker and the MQTT client just like the one between a web browser client and a Web Server.

In this case we only need a trusted server certificate on the Client.

We do not need to create client certificates and keys but this is covered in Creating and Using Client Certificates with MQTT and Mosquitto

Important Note: Many other tutorial on the web also configure username and password authentication at the same time. I don’t recommend you do this as errors could be cause by either SSL or authentication. Only do one thing at one time when testing.

Client Requirements
A CA (certificate authority) certificate of the CA that has signed the server certificate on the Mosquitto Broker.
Broker Requirements
CA certificate of the CA that has signed the server certificate on the Mosquitto Broker.
CA certificated server certificate.
Server Private key for decryption.
Creating and Installing Broker Certificates and keys
To create these certificates and keys we use the openssl software.

For windows you will find the install download files here.

On Linux you can install openssl using :

sudo apt-get install openssl

Although the commands to create the various certificates and keys are given in this Mosquitto manual page. Here is a quick snapshot:



![image](https://user-images.githubusercontent.com/43105907/157416274-2c02368b-deff-4c36-bcac-23bf522009a6.png)
There is a problem with the page because openssl no longer comes with a CA certificate, and so you will need to create your own self signed CA certificate.

You should also note that when you generate keys you shouldn’t use encryption (the -ds3 switch) for the server certificate as this creates a password protected key which the broker can’t decode.

Note the certificates and keys created can be used on the Mosquitto broker/server, and also on a web server, which is why you see the term server used in the Mosquitto manual and not broker.

Overview of Steps
Create a CA key pair
Create CA certificate and use the CA key from step 1 to sign it.
Create a broker key pair don’t password protect.
Create a broker certificate request using key from step 3
Use the CA certificate to sign the broker certificate request from step 4.
Now we should have a CA key file,a CA certificate file, a broker key file, and a broker certificate file.
Place all files in a directory on the broker e.g. certs
Copy the CA certificate file to the client.
Edit the Mosquitto conf file to use the files -details below
Edit the client script to use TLS and the CA certificate. -details below

Note: when entering the country, organisation etc in the form don’t use exactly the same information for the CA and the server certificate as it causes problems. Here is a screen shot of a comment from a reader that brought it to my attention:


![image](https://user-images.githubusercontent.com/43105907/157416377-06559561-04e4-4dbf-aee0-18cd86714540.png)

Detailed Steps
Note this as done on a windows XP machine.

The same commands and procedures apply to linux but the folder locations will be different and you may need to change permissions, as well as using the sudo command.

Step 1:
First create a key pair for the CA

Command is:   openssl genrsa -des3 -out ca.key 2048

![image](https://user-images.githubusercontent.com/43105907/157416479-b82ff49f-5a4a-46f3-b90d-e6102615d078.png)

Note: it is OK to create a password protected key for the CA.

Step 2:
Now Create a certificate for the CA using the CA key that we created in step 1

Command is:  openssl req -new -x509 -days 1826 -key ca.key -out ca.crt


![image](https://user-images.githubusercontent.com/43105907/157416599-69895dd6-2b8c-4737-af6c-55a41d2a34c8.png)


Step 3:
Now we create a server key pair that will be used by the broker

Command is: openssl genrsa -out server.key 2048

![image](https://user-images.githubusercontent.com/43105907/157416689-d96f637a-7d16-471b-a519-cde89876e388.png)


Step 4:
Now we create a certificate request .csr. When filling out the form the common name is important and is usually the domain name of the server.

Because I’m using Windows on a local network I used the Windows name for the computer that is running the Mosquitto broker which is ws4.

You could use the IP address or Full domain name. You must use the same name when configuring the client connection.

Command is: openssl req -new -out server.csr -key server.key

![image](https://user-images.githubusercontent.com/43105907/157416809-3f94e6c8-93c6-4fe2-bdce-d5b98a9837be.png)


Note: We don’t send this to the CA as we are the CA
Step 5:
Now we use the CA key to verify and sign the server certificate. This creates the server.crt file

Command is:  openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 360

![image](https://user-images.githubusercontent.com/43105907/157416911-02bd1889-1d63-47f8-b55a-bad71697079a.png)


Step 6:
The above steps created various files. This is what the directory looks like now:

![image](https://user-images.githubusercontent.com/43105907/157416988-e1b2c7b8-a1c9-4d99-acd1-708dca8e95ab.png)


Note: We don’t need to copy the CA.key file. This file is used when creating new server or client certificates.

Step 7:
Copy the files ca.crt, serever.crt and server.key to a folder under the mosquitto folder. I have used a folder called certs.

on Linux you should already have a ca_certificates folder under /etc/mosquitto/ and also a certs folder.

Use the ca_certificates folder for the CA certificate and the certs folder for the server certificate and key.

Step 8:
Copy the CA certificate file  ca.crt to the client.

Step 9:

Edit the mosquitto.conf file as shown:

![image](https://user-images.githubusercontent.com/43105907/157417104-4acc18b5-a05c-43c0-95f4-f3255ad65958.png)



Notes:

I’ve used the default listener but you could also add an extra listener.
 The ca path is not used as I told it the file location instead.
On my Linux install the entire TLS section of the mosquitto.conf file was missing I had to copy it from my windows install and then edit it. Here is the mosquitto.conf file documentation
Step 10 -Client Configuration:
Edit the client to tell it to use TLS and give it the path of the CA certificate file that you copied over.

I’m using the python client and the client method is tls_set(). Although there are several parameters that you can pass the only one you must give is the CA file as shown below.

client.tls_set(‘c:/python34/steve/MQTT-demos/certs/ca.crt‘).

The python client will default to TLSv1.

You shouldn’t need to change it as the mosquitto broker also defaults to TLSv1.( before v 1.6)

However to change it to TLSv1.2 use:

client.tls_set(‘c:/python34/steve/MQTT-demos/certs/ca.crt’,tls_version=2)

The pub and subscribe scripts that come with the mosquitto broker default to TLSv1.2.

Problems I Encountered and Notes
While creating and working through these procedures i encountered the following problems

Error when connecting due to the common name on the server certificate not matching.
I password protected the server key and the broker couldn’t read it. I found this command which will remove the passphrase from the key –  openssl rsa -in server.key -out server-nopass.key.
Not using the correct name for the broker. I used the IP address and not the name that I entered into the certificate.You can use the tls_insecure_set(True) option to override name checking as a temporary measure.
Authentication errors as I had previously configured my broker to require passwords. Therefore try to start with a clean conf file and beware that the errors you are getting may not be SSL related.
Self Signed Certificates
Currently the Paho python client require a CA certificate file and so it is not possible to use a self signed certificate. I came across a couple github threads relating to this but no real solution.

Testing
If all goes well you should be able to publish and subscribe to topics as normal, but now the connection between client and broker is encrypted.

Unfortunately there is no easy way of seeing this.

This is the Python script I used:

![image](https://user-images.githubusercontent.com/43105907/157417231-dde9e99f-ece9-49d0-a221-1a2cd5ca9269.png)


To test using the mosquitto_pub client use:

![image](https://user-images.githubusercontent.com/43105907/157417313-6b074478-50c1-4a00-9861-128a50c773a7.png)


Failure Example
This shows that the common name you enter on the certificate must match the name used by the client when it connects. If not it doesn’t work.


![image](https://user-images.githubusercontent.com/43105907/157417422-60edc2cc-343e-492a-b836-a0d035279d48.png)


LS Versions
Starting with v1.6 I  the support for tlsv1.1 was removed . You need to add the line

tls_version tlsv1.2
to your configuration file and when testing set the version e.g.

C:\mos>mosquitto_pub -h 192.168.1.41 -p 8883 -t test -m test --cafile c:/python34/steve/mqtt-demos/ca.crt --tls-version tlsv1.2

You can see the change log here -https://mosquitto.org/ChangeLog.txt

Reported Problems and Solutions
Wrong/Old openssl version reported on Centos 7. Update openssl fixed it.
Problems when using capath on mosquitto_pub tool. Use cafile instead -mosquitto_pub -h host.name -u username -P password -t test/topic -p 8883 –cafile ~/keys/ca.crt -m message
Problems with Server name on certificate. Use the tls_insecure_set(True) on the python client or the –insecure switch in the mosquitto_pub tool.
Useful OpenSSL Commands
Verify that a server certificate is signed by a particular CA. Use the Ca.crt file and the server.crt file.

openssl verify -CAfile ca.crt server.crt

it should return

server.crt: OK

Shell Scripts
To save you typing I’ve created two Linux shell scripts that run the commands and create server and client certificates and keys as in this tutorial and the client certificate tutorial.

Download scripts
