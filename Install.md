## Install

Install Node.js and MongoDB on your system. For Linux machines it'd be something like this:

    sudo apt-get install node mongodb

Install project dependencies:

    npm install

Generate self-signed server certificates:

    mkdir ssl && cd ssl
    openssl genrsa -out server-key.pem 2048
    openssl req -new -sha256 -key server-key.pem -out server-csr.pem
    openssl x509 -req -in server-csr.pem -signkey server-key.pem -out server-cert.pem
    rm server-csr.pem

Generate the config and modify it to your requirements:
    
    node ./ -g config

The file config.js will be created on the main folder.

## Run

To run the application:

    node ./

The server is at `https://localhost:3000/`

To run the tests:

    npm test

## Optional
To debug on your local you can use this command to fill all the indicators with 10 random values

    mongo <database> bin/fill_values.js