**1. [Install packages](#install-packages)**  
**2. [Install Neo4j](#install-neo4j)**  
**3. [Clone LogonTracer git repository](#clone-logontracer-git-repository)**  
**4. [Install python3 requirements](#install-python3-requirements)**  
**5. [Install npm](#install-npm)**  
**6. [Install Neo4j driver](#install-neo4j-driver)**  

The following is an example of installing LogonTracer on Debian. Special Thanks to [@nepobef](https://github.com/nepobef) for a very comprehensive [install guide](https://gist.github.com/nepobef/0f378ded038b35324e0106fcff79303c)!

# Install packages
  If you do not have Java 8 installed, please check [this page](http://neo4j.com/docs/operations-manual/current/installation/linux/debian/#debian-ubuntu-prerequisites) and install it.

# Install Neo4j
[Download URL](https://neo4j.com/download/other-releases/#releases) (Neo4j Community Linux/Mac tarball)  
Please check the [Neo4j web site](https://neo4j.com/docs/operations-manual/current/installation/linux/tarball/) and install Neo4j.  
## Change Neo4j configuration to allow remote access 
  ```shell
  $ cd [NEO4J_HOME]
  $ vi conf/neo4j.conf
  ```
Find the Bolt connector section in the config file and enable it to listen on all interfaces
  ```
  # Bolt connector
  dbms.connector.bolt.enabled=true
  #dbms.connector.bolt.tls_level=OPTIONAL
  #dbms.connector.bolt.listen_address=:7687 <-- here
  ```
And modify the line as follows
  ```
  dbms.connector.bolt.listen_address=0.0.0.0:7687 <-- remove the # and insert 0.0.0.0 before the colon
  ```

Find the section for HTTP Connector and enable it to listen on all interfaces
  ```
  # HTTP Connector. There must be exactly one HTTP connector.
  dbms.connector.http.enabled=true
  #dbms.connector.http.listen_address=:7474 <-- this line
  ```
Modify last line as follows
  ```
  dbms.connector.http.listen_address=0.0.0.0:7474 <-- remove the # and insert 0.0.0.0 before the colon
  ```
Restart Neo4j
  ```
  $ ./bin/neo4j console &
  ```
## Login to Neo4j and change the Neo4j user password
From the host OS browser to the your linux with the port 7474.
  ```
  http://[IP_Address]:7474
  ```
Login with the default username(neo4j) and password(neo4j). Then you'll be prompted to change the password.

# Clone LogonTracer git repository
  ```shell
  $ git clone https://github.com/JPCERTCC/LogonTracer.git
  ```
# Install python3 requirements
  ```shell
  $ pip3 install -r LogonTracer/requirements.txt
  ```
# Install npm
Please check [this page](https://linuxconfig.org/how-to-install-nodejs-on-debian-9-stretch-linux) and installing npm.  

# Install Neo4j driver
  ```shell
  $ cd LogonTracer/static
  $ npm install neo4j-driver
  ```

That's it. Now move on to [How to Use](How-to-Use)!
