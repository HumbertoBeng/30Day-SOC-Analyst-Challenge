Day 1 - Creating a Logical Diagram

On the first day we created a Logical Diagram using Draw.io. The reason as to why we create a Logical Diagram as the first step of this project is to have a visual representation of the workflow since this will help us explain the main idea of how this project is going to look like at the end.

First of all we are going to be creating this servers using a Cloud Provider such as VULTR and then we will be managing them using a VPC (Virtual Private Cloud).

For the servers we are going to add 6 servers, 5 that are going to be within the VPC and the last one is going to be a C2 Server which is going to be outside of the network. The first 2 servers consist of a Windows Server with RDP enabled and an Ubuntu Server with SSH Enabled. For the 3rd server, we are going creating a Fleet Server which is the one that will be managing the Windows and Ubuntu Servers.
Next for the 4th server we are going to be dedicating it to an Elastic & Kibana server which is going to be managing the Agents from both the Fleet Server and the Ubuntu and Windows Server. Finally we are going to set the 5th server as an OS Ticket Server, this is going to manage the Ticketing Service created by the alerts from the Elastic and Kibana Server.
The Windows and Ubuntu Servers are going to be configured to forward logs via Agent to the Elastic & Kibana server. We also are going to add two more icons that will represent our Computer or "SOC Analyst Laptop" and an Attacker computer called "Attacker Laptop" which is going to be used with Kali Linux both connected to the internet.

After adding the everything we are going to set the range of the private network, and as such we added the range of 172.31.0.0/24 with a subnet mask of 255.255.255.0.


<img width="775" height="711" alt="30Day-ChallengeDiagram" src="https://github.com/user-attachments/assets/b0729590-4511-47fe-a5df-6613e6dc9d2c" />


Day 2 - ELK Stack

The E from ELK Stack stands for Elasticsearch at its core is a database use to store all kinds of logs and it provides you the capability to search through all the data. Elasticsearch has its own query language called ES/QL (Elasticsearch Query Language) which is begginer friendly.

The L from ELK Stack stands por Logstash this is a pipeline that connects telemetry from various sources into an Elasticsearch instance. There many ways to collect telemetry using Logstash, but the two most popular are Beats and Elastic Agents
  Within Beats there are different types such as:
    - File Beat = Logs
    - Metric Beat = Metrics
    - Packet Beat = Network Data
    - Winlog Beat = Windows Events
    - Audit Beat = Audit Data
    - Heartbeat Beat = Uptime
  Depending on the type of data we want to collect is the type of beat we are going to be using in our machines.

  Elastic Agents is a unified way to collect all sorts of data in a single Agent.

  Logstash also allows us to filter logs that meet certain criteria making it fully customisable to our needs.

The K from ELK Stack stands for Kibana is a web console to query from the logs stored in our Elasticsearch instance. Within this tool there is Kibana Lens which allows us to visualize the information in a more graphic way thus allowing us to create dashboards.


Benefits of using the ELK Stack
1.- It Provides Centralized Logging which allows us to meet compliance requirements and search data
2.- Flexibility, since it allows us to specify what kind of logs we need to obtain thus allowing us to customize the ingestion of logs.
3.- Visualizations which will provide us with information at-a-glance
4.- Scalability, is easy to configure to handle growing environments
5.- Ecosystem, there are many integrations available for the ELK Stack and has a vast community.














