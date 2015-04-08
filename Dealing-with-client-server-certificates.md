
## Creating (self signed) certificates to get the "hello world" example going

The certificates bundled with the hello world example seem to be expired. How
to create new ones? I tried the following recipe (but it didn't work - why?):
    
    mkdir myCertificates
    cd myCertificates
    
    # copy the original DH file
    cp ../dh512.pem  .

    # *** server bit ***
    openssl genrsa -out server.key 2048
    # Provide 'test' as common name for the request:
    openssl req -key server.key -new -out server.csr
    # Self-sign it:
    openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
    # No CA - we are self-signing it (and we use it for client signs later):
    ln -s server.crt ca.crt

    # Wrapping up:
    cp server.crt server.pem; cat server.key >> server.pem

This recipe allows me to start the hello world example:

    ../ssl_server    

We need a similar bit for the client (but I attempt to sign the client CSR with the server key, which is also used as the CA):

    # *** client bit ***
    openssl genrsa -out client.key 2048

    # remember to set the common name to 'test':
    openssl req -key client.key -new -out client.csr

    openssl x509 -req -days 365 -in client.csr -signkey server.key -out client.crt

    cp client.crt client.pem; cat client.key >> client.pem
    
Attempting to use curl:

    $ curl -k --cert client.pem:test  https://localhost:8442
    curl: (58) unable to set private key file: 'client.pem' type PEM

Likely the .pem file that I generated is not correct. Any hints?

## Troubleshooting and debugging

This section contains some helpful pointers when you need to deal with issues
related to keys, certificates and requests.

You can inspect any certificate with the following command:

    openssl x509 -noout -text -in ${certificate}

You can inspect any private key with the following command:

    openssl rsa  -noout -text -in ${keyfile}

You can inspect any certificate request with the following command:

    openssl req  -noout -text -in ${keyfile}

You can inspect who specifically issued a certificate:

    openssl x509 -noout -issuer -subject -in ${certificate}

You can manually verify a certificate (against a ``bundle'' of CA files):

    openssl verify -CApath /my/cabundle -purpose sslserver ${server.crt}

You can also manually verify a certificate against one CA file:

    openssl verify -CAfile ca.crt client.crt 
