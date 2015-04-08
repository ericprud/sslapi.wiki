# Troubleshooting and debugging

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
