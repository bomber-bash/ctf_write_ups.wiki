Learn clustering and attribution by analyzing multiple intrusions against a fictitious research company called EnvolveLabs. This time the threat activity is tricky tricky! This is a good example of ways attribution can be challenging.

Objectives
* How to apply foundational security analysis skills to analyze security log data
* How to “pivot” between datasets using indicators or patterns of interest
* How to identify tactics, techniques, and procedures (TTP's) based on observed threat activity
* How to cluster patterns of threat activity based on overlaps in adversary trade craft and TTP's

Getting to know the tables and data
* First we have to know about the company we are trying to defend and its overall infrastructure. 
    *Envolve is a med-tech startup with goals of designing a flexible vaccine.
    * There is a potential phishing campaign and there is a alert that someone clicked the malicious domain. 

* Now we have to become familiar with the logs made available to us.
    
    * On the top of dashboard we can click the "About Data" tab to show information about the tables.
<img width="817" height="645" alt="Screenshot from 2025-09-25 14-19-08" src="https://github.com/user-attachments/assets/58066af8-f68e-483e-99cd-58498aae0c6b" />

    * Additionally we can do a `.show tables` query
<img width="656" height="752" alt="Screenshot from 2025-09-25 14-20-56" src="https://github.com/user-attachments/assets/9cef65ac-c827-4dd1-814c-7b851738f752" />
    
    *Lastly to see the data without using too much compute power we can do a `take 10` for our desired table. 

Section 2

Which user has the file named ResearchBibliographyGenerator.zip on their machine?
* Looking at our table descriptions for FileCreationEvents we can start with this.
     * `FileCreationEvents
        | where filename has "ResearchBibliographyGenerator.zip"
        | join kind=inner   Employees on hostname`
     * the `join` line will join the tables so that we can easily pull the users name. 

When did the user from question 1 download ResearchBibliographyGenerator.zip?
* The query will also have the timestamp but we will need to reformat it so it matches the expected input.

What domain did the user download the file from?
* Here we can look at the 'Emails` tables to look for the link column that has the token 'ResearchBibliographyGenerator.zip'
* Additionally we can also filter for the targeted user to be the recipient.
* We got a hit! Its important to keep notes like the email of the sender and domains/urls/attachments/recipients in the emails.

Let's look at emails sharing the same subject as the mail in question 3a. What other domains were seen in the links?
* deprived.tech

Who was the email in question 3 sent by?
* john-n-johnmoderno@yahoo.com

What was the subject of the email in question 3?
* Research opportunties! Apply today

What “interview” themed subject was sent by an actor-controlled email address associated with the email in question 3?
* Interview Request - Recent research article

Which “fda” themed email address sent an email with the subject from question 3d?
* pfizar.fda@hotmail.com


What other .science domain is closely associated via Passive DNS to this cluster of activity and the domain used to deliver ResearchBibliographyGenerator.zip?
* This time we will look into the `PassiveDNS` and storing list of ip's associated with domain of the previous question and using that list to look for more domains. 
* Now we have 2 potentially malicious domains. 

Which .dll file was dropped on the victim machine shortly after the user downloaded the zip: ResearchBibliographyGenerator.zip?
* On the `ProcessEvents` table we can filter for our target hostname and events that occured after downloading the .zip file from the malicious domain.
*  Here we see various commands the are in line with enumeration and malicious activety like `whoami`, `ipconfig`, `mimikatz`, procdump for lsass, `copy` and `curl` commands to a pastebin site. 
* Additionally we can grab the `parent_process_name` and the parent `parent_process_hash` to see which other users were hit, and there were many. 

Which six letter reconnaissance command was executed on the machine of the user that loaded the implant from question 5?
* `whoami`

What IP address does the DLL from question 5 beacon to?
* 199.57.49.250

The DLL file from question 5 is observed on VirusTotal under what file name?
* S4ZD8JVW.dat
* This is just a test file but we are proceeding with this invesctigation as if it were real (https://www.eicar.org/download-anti-malware-testfile/) 

What is the domain name of the legitimate service the adversary used to exfiltrate data from the victim machine?
* pastebin.com

Section 3
How many emails contained the domain clan.io
* looking at link column in the Email table we can use the 'has' operator to look for the token "clan.io"
* We have an interesting promotion subject line and sender, and two employees received this link. 
<img width="1147" height="393" alt="Screenshot from 2025-09-25 15-49-19" src="https://github.com/user-attachments/assets/1a5c44b5-c7aa-49a3-a83d-5f02d9e63bc6" />

What email address sent the domain clan.io?
* gaara@qq.com
* This sender also sent various emails to other employees with different links and all of the subject lines being Naruto (anime) based.

What was the subject line of the emails containing the domain clan.io?
* 50% discount on Naruto anime this weekend

What is the name of the user who clicked on the clan.io link?
* Erica Wilson
* without joining we have to look across multiple tables like the "Emails", "Employees", and finally the "OutboundBrowsing" to get the relevant values to find who initiated an oubound click the malicious link in the email. 
* `OutboundBrowsing
| where src_ip == "192.168.2.19" or src_ip == "192.168.1.219"
| where url has "clan.io"`, two ips that were associated with the malicious emails.

What actor IP was used to compromise the account of the user identified in question 1d?
* 223.80.243.56
* We will have to look across info of various tables again, "PassiveDns", and "AuthenticationEvents".
* From PassiveDns we can gather all of the associated ips of "Clan.io" then use those ips to see who logged in as Erica Wilson.
<img width="1182" height="760" alt="Screenshot from 2025-09-25 16-07-08" src="https://github.com/user-attachments/assets/34374f7a-25d0-4889-bc47-10aa19c033e9" />

How many accounts did the actor compromise using the IP identified in question 2?
* 8

What .info domain shared IPs with domain clan.io?
* arbiters-tail.info
* We can use the same variable we created in the previous question but look into the PassiveDns table.
* Threat actors will use the same ip but flux it with various domains. 

The login activity exhibited by the user agent above is an example of this attack (2 words)?
* password spray

Which password (hash) was used in failed login attempts against 40 unique accounts?
* 1a594fcb-ac60-6f03-bea6-39dd3fdba026
* `AuthenticationEvents
| where result == "Failed Login"
| summarize UserCount = dcount(username) by password_hash`

We can pivot off of the IPs we can find by looking at the PassiveDNS results associated with the domain swindled.bio. One of these IP addresses had inbound network requests to our network and was searching specific terms as seen in their web requests.
Looking at their web requests, what terms are they looking for on the company website?
* research priorities

One user was targeted at 21:52 on 2022-01-07 from the IP identified in (2a). Which actor domain was used to initially target this user via phishing?
* activists.tk

Who was the IT associate targeted using the domain identified in question 6?
* Blake Welsh




































 