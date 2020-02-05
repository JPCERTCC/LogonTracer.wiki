**1. [Start LogonTracer](How-to-Use#start-logontracer)**  
**2. [Accessing the Web GUI](How-to-Use#accessing-the-web-gui)**  
**3. [Import EVTX](How-to-Use#import-evtx)**  
**4. [Search and visualize the event log](How-to-Use#search-and-visualize-the-event-log)**  
**5. [Importance rank of accounts and hosts](How-to-Use#importance-rank-of-accounts-and-hosts)**  
**6. [Timeline](How-to-Use#timeline)**  

# Start LogonTracer
  Start LogonTracer by the following command option **-r**.  
  Use -h to see help message.  
  ```shell
  $ python3 logontracer.py -r -o [PORT] -u [USERNAME] -p [PASSWORD] -s [IP Address]
  ```  
  * -r: Launch web server
  * -o: Port number where the web server operates (ex: 8080)
  * -u: Neo4j username (“neo4j” by default)
  * -p: Neo4j password
  * -s: Address where the web server operates (ex: localhost)

# Accessing the Web GUI
  Access **http://[LogonTracer_Server]:8080/** via Web browser. Please make sure to enable JavaScript on your browser.  

  **Supported browsers**
  * Mozilla Firefox  
  * Google Chrome  
  * Microsoft Edge  

# Import EVTX
  Import the event log using Web GUI or logontracer.py. After importing EVTX, you need to **reload the web page**.  

## importing by Web GUI
  Event log can be imported with upload EVTX button. Supported file format is EVTX or XML(exported Event Viewer). If the import of the EVTX file is not successful, please check the "Log" button.  
  To add a log, enable "Add additional EVTX or XML files".  
  ![Upload EVTX File](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/upload.png)

## importing by python script
  Event log can be imported by logontracer.py option **-e** or **-x**.  
  ```shell
  $ python3 logontracer.py -e [EVTX File] -z [TIME Zone] -u [USERNAME] -p [PASSWORD] -s [IP Address]
  ```
  or
  ```shell
  $ python3 logontracer.py -x [XML File] -z [TIME Zone] -u [USERNAME] -p [PASSWORD] -s [IP Address]
  ```
  * -e: EVTX filename to import
  * -x: XML filename to import
  * -z: Time zone (ex: +9, -5)

  When successfuly imported, you will get messages like below.
  ```shell
  $ python3 logontracer.py -e Security.evtx -z -3 -u neo4j -p password -s localhost
  /usr/local/lib/python3.5/dist-packages/statsmodels/compat/pandas.py:56: FutureWarning: The pandas.core.datetools module is deprecated and will be removed in a future version. Please use the pandas.tseries module instead.
  from pandas.core import datetools
  [*] Script start. 2017/12/17 22:02:27
  [*] Delete all nodes and relationships from this Neo4j database.
  [*] Parse the EVTX file Security.evtx.
  [*] Next recode number is 62032.
  [*] Time zone is -3.
  [*] Start parsing the EVTX file.
  [*] Now loading 62000 records.
  [*] Load finished.
  [*] Total Event log is 62031.
  [*] Calculate PageRank.
  [*] Calculate ChangeFinder.
  [*] Creating a graph data.
  [*] Creation of a graph data finished.
  [*] Script end. 2017/12/17 22:15:04
  ```

## Notes for Import EVTX
  Importing the EVTX file takes time to parse the file. To speed up, please convert the EVTX file to the XML file with the Event Viewer or wevtutil and import it.

### wevtutil

  ```shell
  > wevtutil qe Security /f:XML
  ```

# Search and visualize the event log
  Use the navigation bar to search for account name, host name, IP address, event id and event count. You can also download graph data of CSV, JPG, PNG and JSON by Export button.  
  ![Web GUI Navigation Bar](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/nav_bar.png)  

  * search: Visualization of search host name and account name.  
  * search path: Search for how exploit the administrator account from the account. (only one Username)  

  Also you could filter events with time range from filter panel.   
  ![Web GUI Filter panel](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/filter_panel.png)

## Sidebar
  Use drop-down menu to search for account names matching specific criteria.  
  <img src="https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/side_bar.png" width="200">
  * All users: Visualizing all users and hosts.  
  * SYSTEM privileges: Visualizing users with system privileges.  
  * NTLM Remote Logon: Visualizing remote logon users and hosts using NTLM authentication. If not using NTLM authentication, it may be pass-the-hash.
  * RDP Logon: Visualizing RDP logon users and hosts (Logon type: 10).  
  * Network Logon: Visualizing logon users and hosts  from remote network (Logon type: 3).  
  * Batch Logon: Visualizing batch server logon (Logon type: 4).  
  * Service Logon: Visualizing Services Control Manager logon (Logon type: 5).  
  * ms14-068 exploit failure: Visualizing the error log that the ms14-068 exploit failed.  
  * Logon failure: Visualizing failed logon.  
  * Detect DCSync/DCShadow: Visualizing DCSync and DCShadow logs.  
  * Add/Delete Users: Visualizing deleted or added users.
  * Domain Check: Visualizing all domain names. If an attacker is intrude into a network, there may be a malicious domain name.
  * Audit Policy Change: Visualizing changed audit policy.
  * Diff Graph: Compare specific two days and view the unique events.

## Node details (what icons on your graph means)
  * ![Node Red](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/node_red.png) SYSTEM privileges account  
  * ![Node Blue](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/node_blue.png) Standard user account  
  * ![Node Green](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/node_green.png) IP address and host  

# Importance rank of accounts and hosts
  LogonTracer is able to provide leveraged accounts/hosts by ranking. LogonTracer performs network analysis and statistical analysis on the event log graph, and creates a ranking based on the “centrality” of each node. Centrality is an index which indicates each node’s proximity to the centre in a network. For calculation of centrality, PageRank is applied. PageRank is an algorithm for checking the importance of web pages. LogonTracer uses PageRank to examine the importance of accounts and hosts in a domain network. An account with high PageRank logs on to many hosts may be used by the attackers' lateral movement. Also, by analyzing the transition of event ID with Hidden Markov Model and checking accounts that make a transition different from usual such as Pass-the-Ticket, the accuracy of PageRank is improved.  
  ![PageRank List](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/rank.png)

# Timeline
  Timeline button displays hourly event log counts in time series. Timeline has two display formats, table and graph. Hosts with drastic changes are highlighted. For detecting the increase of the count, Change Finder is applied as an anomaly detection method.  To download timeline summary and detailed CSV data, click "Download".  
###### Table
  ![Timeline](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/timeline.png)
###### Graph
  ![Timeline_graph](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/timeline_graph.png)  
