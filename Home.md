<p align="center">
<br>DSpace Deployment in AWS<br>
<br>Weekly Status Report<br>
<br>For week ending 20/10/2017
</p>

| Milestone      | Planned Date       | Actual Date  | Comments 
| ------------- |:-------------:| -----:|    ------------        |
| Category 6 and 7
| Task1:Components & features isolation PoCs and Pilot testing| 16-Oct-17  | 20-Oct-17 | In Progress
| Task 2:Asynchronous component interaction experimentation & tests | 16-Oct-17|   20-Oct-17 | In Progress

<b>Week’s Plan</b>
<br>Category 6 and Category 7</br>

<b>Category 6's Summary</b>
<br>Components & features isolation PoCs and Pilot testing.</br>

<b>Tasks</b>
<br>Task 1: Testing using jmeter on App & EFS (continuation)</br>
<br>Task 2: Cloudwatch/Grafana Monitoring/Datadog  (continuation)</br>

<b>Accomplishment</b>

Ongoing Test on Java WebApp & EFS performance.

<b>Category 7's Summary</b>

Asynchronous component interaction experimentation & tests. 

<b>In-progress - import of data to DSpace accounts.</b>

<b>Accomplishment</b>

(i) <b>Component Interaction.</b> Different components Apache, webapp (java), Dspace(accounts) storage on both EFS & Postgres DB interact seamlessly. 

<br> (ii) Dummy Data Generation: Used the DSpace "dummy data" script (dsogen) to generate sample production data. We generated 700,000 PDFs each with a minimum of 10 pages and maximum of 15 pages. The total size of the data is approximately 56 GB.</br>

<br> (iii) Monitoring/Tests. We have actively tested using jmeter simulating between 300 and 500 users on all DSpace accounts concurrently for approximately 30minutes initially and monitoring using  AWS CloudWatch, Grafana and Datadog. Tests conducted will give us an accurate assessment of a DSpace production environment workloads.The import progress as as the time of this report was as follows:</br>
<br> - dspace.dddke.net - 249028 PDFs (10 - 15 pages) - (Approximately 19.2 GB) </br>
<br> - dspace1.dddke.net - 128991 PDFs (10 - 15 pages) - (Approximately 10.3 GB) </br>
<br> - dspace2.dddke.net - 38532 PDFs (10 - 15 pages) -  (Approximately 2.7 GB) </br>

<b> Issues </b>
<br> 1. Generation and import of huge amounts of dummy data takes considerably lot of time <b>{upload -appx. for 20GB longer that expected}.</b> </br>
<br> 2. PostgresDB <b>CPU maxing-out for the period of testing (t2.large RDS instance)</b> </br>
<br> 3. EFS Burstcreditbalance significantly reduces during the period of test, over a few next tests will undertake <b>longer periods with all dspace accounts</b> </br>

<b>Plans for next week</b> 
<br>Complete Category 6 and Category 7</br>
<br>Start Category 8 and Category 9</br>

<p align="center">
<br> <b>Testing & Monitoring</b> </br>
<br> <b>For week ending 20/10/2017</b> </br>
</p>
