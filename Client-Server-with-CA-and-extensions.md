# Setting up a CA

Create 2 directories

    mkdir certs private

Create certificate db

    cd private
    # create serial
    echo 100001 >serial
    # create index file
    touch certindex.txt certindex.txt.attr

Create a configuration file in the main directory (named openssl.conf)

	#
	# OpenSSL configuration file.
	#
	  
	# Establish working directory.
	  
	dir                    = .
	 
	[ ca ]
	default_ca                = CA_default
	  
	[ CA_default ]
	 
	dir                    = .
	RANDFILE    = $dir/private/.rand    # private random number file
	 
	serial                     = $dir/serial
	database                   = $dir/certindex.txt
	new_certs_dir              = $dir/certs
	certificate                = $dir/cacert.pem
	private_key                = $dir/private/cakey.pem
	default_days               = 3650
	default_md                 = default
	preserve                   = no
	email_in_dn                = no
	name_opt     = ca_default        # Subject Name options
	cert_opt     = ca_default        # Certificate field options
	policy                     = policy_match
	unique_subject               = no
	 
	# Important additions to support extensions
	x509_extensions = x509_extensions     # The extensions to add to the cert
	 
	copy_extensions = none          # Don't copy extensions, we want to set them ourselves
	 
	[ x509_extensions ]
	 
	basicConstraints            = CA:TRUE
	subjectKeyIdentifier        = hash
	authorityKeyIdentifier      = keyid:always,issuer:always
	 
	# For the CA policy
	[ policy_match ]
	countryName        = match
	stateOrProvinceName    = optional
	organizationName    = match
	organizationalUnitName    = match
	commonName        = supplied
	emailAddress        = optional
	 
	# For the 'anything' policy
	# At this point in time, you must list all acceptable 'object'
	# types.
	[ policy_anything ]
	countryName        = optional
	stateOrProvinceName    = optional
	localityName        = optional
	organizationName    = optional
	organizationalUnitName    = optional
	commonName        = supplied
	emailAddress        = optional
	  
	[ req ]
	default_bits              = 2048            # Size of keys
	default_keyfile           = key.pem        # name of generated keys
	default_md                = md5                # message digest algorithm
	string_mask               = nombstr        # permitted characters
	distinguished_name        = req_distinguished_name
	req_extensions            = v3_req
	  
	[ req_distinguished_name ]
	# Variable name                Prompt string
	#-------------------------      ----------------------------------
	0.organizationName         = Organization Name (company)
	organizationalUnitName       = Organizational Unit Name (department, division)
	countryName                = Country Name (2 letter code)
	countryName_min            = 2
	countryName_max            = 2
	commonName                 = Common Name (hostname, IP, or your name)
	commonName_max             = 64
	  
	# Default values for the above, for consistency and less typing.
	# Variable name                Value
	#------------------------      ------------------------------
	organizationalUnitName_default    = Maastro
	0.organizationName_default      = Custodix
	countryName_default             = BE
	  
	[ v3_ca ]
	basicConstraints            = CA:TRUE
	subjectKeyIdentifier        = hash
	authorityKeyIdentifier      = keyid:always,issuer:always
	  
	[ v3_req ]
	basicConstraints            = CA:FALSE
	subjectKeyIdentifier        = hash

Create the CA

    openssl req -new -x509 -extensions v3_ca -keyout private/cakey.pem -out cacert.pem -days 3650 -config ./openssl.conf

# Create a server certificate

Create CSR

    openssl req -new -nodes -out server.csr -keyout private/server.pem -days 3650 -config ./openssl.conf

Sign the CSR

    openssl ca -out server.crt -days 3650 -config ./openssl.conf -infiles server.csr

# Create a client certificate

Create CSR

    openssl req -new -nodes -out client.csr -keyout private/client.pem -days 3650 -config ./openssl.conf

Sign the CSR

    openssl ca -out client.crt -days 3650 -config ./openssl.conf -infiles client.csr

# Run an example

Copy the contents of the server certificate and key to a file, copy all necessary files to the same directory

    mkdir sample
    cat server.crt private/server.pem > sample/server.pem
    cp dh512.pem sample
    cp cacert.pem sample/ca.crt
    cp server.exe sample

Run the server

    server.exe --serve https://localhost:8442/SSLAPI

Run a client

     cp private/client.pem client.pem
     curl -k --cert client.crt --key client.pem https://localhost:4242/SSLAPI

# Handle custom extensions (read/write access)

Custom extensions can be added to the client certificate when signing them with the CA certificate. This can be done in 2 steps.

## Openssl.conf

Add the following lines to the bottom of openssl.conf. **IMPORTANT NOTE: 1.2.3.4 is a placeholder oid, in an actual production system an official OID should be requested!**

	[ v3_read ]
	basicConstraints            = CA:FALSE
	subjectKeyIdentifier        = hash
	# Rights 
	1.2.3.4=ASN1:UTF8String:READ
	 
	[ v3_write ]
	basicConstraints            = CA:FALSE
	subjectKeyIdentifier        = hash
	# Rights
	1.2.3.4=ASN1:UTF8String:WRITE

## Create a client certificate with read access

Access rights are configured when signing the incoming client CSR. An example of this:

    # Create a new client CSR
    openssl req -new -nodes -out client2.csr -keyout private/client2.pem -days 3650 -config ./openssl.conf

The CSR should be signed and a new extension should be added. -extensions v3_read should be added for read rights, v3_write for write rights.

    # Generate a certificate with read rights
    openssl ca -out client2.crt -days 3650 -config ./openssl.conf -extensions v3_read -infiles client2.csr

Test this setup:

    # Start the server
    server.exe --serve https://localhost:4242/SSLAPI
     
    # Start an openssl s_client to verify initially
    openssl s_client -showcerts -connect localhost:4242 -CAfile cacert.pem -key client2.pem -cert client2.crt
     
    # If the server gives output "Extension 1.2.3.4 has value READ", test the actual client
    client.exe --service https://localhost:4242/SSLAPI client2.crt client2.pem test ca.crt dh512.pem