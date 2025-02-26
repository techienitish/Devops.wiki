Types:
* 1: Application L B - layer 7
* 2: Network L B - Layer 4
* 3: Classic L B - supports both Layer 4 & 7.

## ALB:
* Listeners protocols - HTTP/HTTPS
* TLS/SSL termination 
* IAM Certificates
* ACM Certificates with automated Rotation
* Websockets (HTTP upgrade)
* X -forwarded HTTP headers
* IPV6 Support 

## NLB:
* Listeners protocols - TCP/UDP/TLS
* TLS/SSL termination 
* IAM Certificates
* ACM Certificates with automated Rotation
* Websockets (HTTP upgrade)
* X -forwarded HTTP headers
* IPV6 Support 
* Static IP
* AWS PrivateLink

## CLB:
* Listeners protocols - TCP,SSL,HTTP,HTTPS
* TLS/SSL termination 
* IAM Certificates
* ACM Certificates with automated Rotation
* X -forwarded HTTP headers


What is SSL/TLS Termination or SSL offloading?
SSL termination refers to the process of decrypting encrypted traffic before passing it along to a web server.
The Load Balancer/Proxy decrypts incoming HTTPS traffic and sends it to the backend server without encryption.

Why do we need SSL Termination?
It  improves web server performance and simplifying SSL management. By offloading encryption processes to a dedicated device or load balancer, organizations can optimize their network performance while maintaining secure communication between clients and servers.

![image](https://github.com/user-attachments/assets/f7edb036-7257-43c9-97d9-12d53f536a97)

HTTP works on Port 80
HTTPS works on Port 443


The load balancer will decrypt incoming traffic to read each message's headers and contents (determining routing behaviors) before forwarding those requests to active servers. From there, servers send responses back to those clients. 


Client Connectivity ->

User -> Route53 (DNS -> Response - CNAME -> Load Balancer IP)

### Algorithm of ALB:

* Round Robin request routing
* Least Outstanding request routing
* Routes per HTTP request