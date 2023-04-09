# mTLS Certificates 

## Concept Overview 
Once implant has been generated, there must also be a private key and public key that is also generated (a unique pair) in order for mTLS communication. In terms of mTLS, also known as mutual TLS, it is a two way verification process to ensure authentication between two networks connections. 

## Concept in Terms of Our Application 
In terms of our application it makes sure that all communication is encrypted between the server and implants. This means the server and implants can verify who they are communicated with. 

## Specifics 
Avocado uses RS based X.509 certificates to establish mTLS connections between the implants and the C2 server. 
