## Intro
Slingway Inc., a toy company, has noticed suspicious activity on its e-commerce web server and potential changes to its database. As a SOC analyst we are tasked with looking into the web server logs and uncover any instances of malicious activity.

For our investigation we'll be using an Elastic Stack instance containing log from the suspected attack. The Slingway's IT staff mentioned the suspicious activity started on July 26, 2023. 

As a SOC Analyst, we have to create a timeline events and present our findings to answer questions such as: 

* What vulnerabilities did the attacker exploit on the web server?
* What user accounts were compromised?
* What data was exfiltrated from the server?

Setup
First we have to set up our time range so that we can focus on the relevant logs, from July 26, 2023 to 1 day after as a start. The timeline chart in the elastic interface show us that all of the logs are within a 1 hour range from 14:00 - 15:00. We also have to setup the fields that are presented on the elastic dashboard. Fortunately, the popular fields on the left sidebar show us the most relevant fields we can use to start forming our dashboard. We will be using the following fields: 
* @timestamp
* transaction.remote_address
* http.url
* response.status
* http.method
* request.headers.User-Agent
* request.request_line

![image](https://github.com/user-attachments/assets/4da10099-f44e-4112-8a8f-072f73d10bbc)

Investigation

To get started It's always best to get an overview of web traffic activity and see if anything sticks out. Looking into the top values of transaction.remote_address we see an outlier IP address that has been sending numerous requests to our webserver `10.10.2.15`. 
![image](https://github.com/user-attachments/assets/b2e51ff9-8b04-4ce6-b039-d0dcb890db44)

Filtering for this IP address, we see more interesting tactics that were used. The most popular fields for the request.headers.User-Agent show values that are associated with Nmap, GoBuster and Hydra User-Agents, tools that are used to enumerate and for brute-forcing credentials.
![image](https://github.com/user-attachments/assets/c0bc29d1-d75e-4561-9770-b11e7b290c0e)

In using these tools, it makes sense that the `10.10.2.15` IP address was an outlier in the number of requests because they are looking for a initial point of entry into the webserver. Investigating further into the http.url fields we see that the login page `/admin-login.php` was accessed a lot, possibly for brute-forcing from the Hydra tool and another interesting folder `/phpmyadmin` which we will note. 
![image](https://github.com/user-attachments/assets/f8bb0d06-52b0-4b3b-b9ed-4354bf92e6b6)

Filtering further for `http.url: /admin-login.php` and `response.status: 200` we see that the hacker found the credentials to login with IP address `10.10.2.15`. The username-password combination used to access the webserver was found in the request.headers.Authorization field in base-64 encoding. 
![image](https://github.com/user-attachments/assets/398d213b-0528-4869-93a5-f5e09d6c938d)

Now that we have the time when hacker gained access to the webserver we should now look to see what resources were accessed after entry. Here I used the `@timestamp` field to make a filter starting with time of initial login and added a few hours as the end time. Almost immediately the hacker uploaded a suspicious file, a POST request, that is typically used to send data to a server to create/update a resource. 
![image](https://github.com/user-attachments/assets/e8431ca0-23c8-4d47-836c-ed2d54df9f3e)

The name of the uploaded file made it easy enough to make out what its purpose was, a web shell. The web shell made enumeration requests such as `whoami`, `pwd`, and `ls` among other requests. 
![image](https://github.com/user-attachments/assets/8c3c97de-ca46-40c4-8ad2-f1a6ff7925a1)

Looking into our notes from earlier, we know that the `/phpmyadmin` folder was frequently accessed. Digging into these logs we see interesting logs for `http.url` requests, we will focus on ones that have contain string 'db' in them. Now we have reduced all the logs to about 14 logs so we can investigate the requests paths of interest like `/phpmyadmin/tbl_change` and `/phpmyadmin/tbl_export` which tells us which databases were exported and and which changes to hacker made to our database. However, another string that seems to better pull logs where tables have been interacted with is 'tbl'.

![image](https://github.com/user-attachments/assets/78e8c37b-c699-4ac7-bab2-427e60447ed2)

![image](https://github.com/user-attachments/assets/010c6f39-0136-429a-a0c5-99f98ee4236d)







