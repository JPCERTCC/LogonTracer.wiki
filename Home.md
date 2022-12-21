# LogonTracer
LogonTracer is a tool to investigate malicious logon by visualizing and analyzing Windows active directory event logs. This tool uses [PageRank](https://en.wikipedia.org/wiki/PageRank), [Hidden Markov model](https://en.wikipedia.org/wiki/Hidden_Markov_model) and [ChangeFinder](https://pdfs.semanticscholar.org/c5bc/7ca31914d3cdfe1b2932cbc779875e645bbb.pdf) to detect malicious hosts and accounts from event logs. This tool visualizes the following event ids related to Windows logon based on [our previous research](https://www.first.org/resources/papers/conf2016/FIRST-2016-105.pdf).  

* **4624**: Successful logon  
* **4625**: Logon failure  
* **4768**: Kerberos Authentication (TGT Request)  
* **4769**: Kerberos Service Ticket (ST Request)  
* **4776**: NTLM Authentication  
* **4672**: Assign special privileges  

More details are described in the following documents:     
* [Visualise Event Logs to Identify Compromised Accounts - LogonTracer -](https://blogs.jpcert.or.jp/en/2017/11/visualise-event-logs-to-identify-compromised-accounts---logontracer-.html)  
* [Investigate Unauthorised Logon Attempts using LogonTracer](https://blogs.jpcert.or.jp/en/2018/01/investigate-unauthorised-logon-attempts-using-logontracer.html)  

![LogonTracer](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/sample.png)  

**Dark Mode**

![LogonTracer](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/sample_dark.png)  

## Manual
### [1. Home](wiki/Home)
### [2. Hot to Install](wiki/how-to-install)
### [3. How to Use](wiki/how-to-use)
### [4. Combining LogonTracer with Elasticsearch](wiki/combining-logontracer-with-elasticsearch)
### [5. Jump start with Docker](wiki/jump-start-with-docker)
### [6. Setup with Docker Compose](wiki/setup-with-docker-compose)
### [7. Setup with SSL](wiki/setup-logontracer-with-ssl)
### [8. Configuration](wiki/configuration)
### [9. Important Notes](wiki/Important-Notes-(audit-policy-change-on-client-side))
