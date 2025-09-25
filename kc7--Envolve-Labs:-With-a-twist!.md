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





 