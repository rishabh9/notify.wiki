> NOTE: All instructions below are based on the assumption that you are using a Linux system like Ubuntu.

Add the following line to your `/etc/apt/sources.list`

    deb http://www.rabbitmq.com/debian/ testing main

To avoid warnings about unsigned packages, add the public key to your trusted key list:

    wget https://www.rabbitmq.com/rabbitmq-signing-key-public.asc
    sudo apt-key add rabbitmq-signing-key-public.asc

Run

    sudo apt-get update
    sudo apt-get install rabbitmq-server
