<p align="center">
<b><br>DSpace Deployment in AWS<br>
<br>Weekly Status Report<br>
<br>For week ending 6/10/2017<br></b>
</p>

| Milestone        | Planned Dates    | Actual Dates  | Comments 
| ------------- |:-------------:| -----:| ------- |
| Category 5 and 6
|   Task 1: Decoupling Components & Layers with AWS capabilities| 02-Oct-17 | 03-Oct-17 | Accomplished
| Task 2:Components & features isolation PoCs and Pilot testing| 03-Oct-17     |   06-Oct-17 | In progress

<br><b>Week’s Plan:</b></br>
<br>Improve on Category 5 <b>(Decoupling Components & Layers with AWS capabilities)</b> and complete Category 6 <b>(Components & features isolation PoCs and Pilot testing)</b></br>

<br><b>Category 5's Summary</b></br>

Decoupling Components & Layers with AWS capabilities. 
<br>We have moved from t2.large to t2.xlarge after adding additional two(2) DSpace instances(accounts)  to make a single EC2 server run five(5) dspace instances(accounts).</br>

<b>Accomplishments</b>
<br>Making use of the following AWS services:</br>

<br>Route 53. We have 5 Alias record sets pointing to internet facing ELB which has our EC2 servers</br>

 <br> - http://dspace.dddke.net (1st DSpace running on Tomcat 1 - port 8080)</br>
 <br> - http://dspace1.dddke.net (2nd DSpace running on Tomcat 2 - port 8081)</br>
 <br> - http://dspace2.dddke.net (3rd DSpace running on Tomcat 3 - port 8082)</br>
 <br> - http://dspace3.dddke.net (4th DSpace running on Tomcat 4 - port 8083)</br>
 <br> - http://dspace4.dddke.net (5th DSpace running on Tomcat 5 - port 8084)</br>

 <br><b>N/B:</b></br>
 <br>Each of the DSpace(account) can be accessed via the 5 subdomains above using the following credentials:</br>
<br>Email: dspace.project@digitaldividedata.com</br>
                            <br>Password: 12#dsp@c3</br>
<br><b>Each subdomain represents a different DSpace Instance.</b></br>
<br><b>ELB</b>. We have an internet-facing ELB which routes traffic to our Tomcat EC2 servers.</br>
 <br><b>EC2 AMI</b>. We have Apache, Tomcat and DSpace setup and installed. </br>
<br>DSpace installation directory mounted on EFS (/efs) a/efs/dspace, /efs/dspace1, /efs/dspace2, /efs/dspace3, /efs/dspace4)</br>
<br><b>AutoScaling</b>. The architecture is now configured  to scale up or down according to two policies which check <b>MemoryUtilization</b> (a custom metric). These policies are:</br>
<br><b> - dspace_increase:</b> executed when the alarm Increase Group Size is breached (MemoryUtilization >= 90 for 300 seconds). When this happens, an instance is added to the Autoscaling Group and waits for 300 seconds before allowing another scaling activity.</br>
<br><b> - dspace_decrease:</b> executed when the alarm Decrease Group Size is breached (MemoryUtilization <= 80 for 300 seconds). When this happens, an instance is removed from the Autoscaling Group using the <b>NewestInstance </b>termination policy and waits for 300 seconds before allowing another scaling activity. </br>
<br><b>RDS.</b> We are using RDS Postgres DB Instance for our databases <b>(dspacedb, dspacedb1, dspacedb2, dspacedb3 and dspacedb4).</b></br>
<br><b>EFS.</b> We have successfully implemented and tested this, we have mounted the 3 dspace folders onto the EFS <b>(/dspace, /dspace1, /dspace2, /dspace3 and /dspace4).</b> This allows sharing of resources amongst EC2 Tomcat instances. </br>

<br><b>Category 6's Summary</b></br>
<br><b>Components & features isolation PoCs and Pilot testing.</b></br>
<br><b>Tasks</b> </br>
<br>Task 1: Testing using jmeter</br>
<br>Task 2: CloudWatch Monitoring</br>
<br>Task 3: Grafana (RDS and EFS)</br>

<br><b>Accomplishment</b></br>
<br>Successfully tested & monitored based on the attached report</br>

<br><b>Plans for next week </b></br>
<br>Continue with Category 6 and start Category 7</br>


