> NOTE: All instructions below are based on the assumption that you are using a Linux system like Ubuntu.

### Compiling And Installing Protobuf Compiler

    $ wget https://github.com/google/protobuf/releases/download/v2.6.1/protobuf-2.6.1.tar.gz
    $ tar -xvf protobuf-2.6.1.tar.gz
    $ cd protobuf-2.6.1
    $ ./configure
    $ make
    $ make check
    $ sudo make install

### Compiling And Installing Java Protocol Buffers Runtime Library

Continuing in the same folder as in the above instructions...

    $ cd java
    $ mvn test
    $ mvn install -DskipTests

The resulting artifact can be referenced as 

      <dependency>
        <groupId>com.google.protobuf</groupId>
        <artifactId>protobuf-java</artifactId>
        <version>2.6.1</version>
      </dependency>

To install the 'Lite' version use the lite profile

    $ mvn install -P lite -DskipTests
    
and the resulting artifact can be referenced as

      <dependency>
        <groupId>com.google.protobuf</groupId>
        <artifactId>protobuf-java</artifactId>
        <version>2.6.1</version>
        <classifier>lite</classifier>
      </dependency>