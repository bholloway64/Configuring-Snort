# Configuring Snort

## Objective


The objective of this project/lab is to practice Snort configuration, writing rules, and analyzing traffic with a focus on alert and logging capability. 

### Skills Learned

- Gained knowledge of IPS/IDS capability and use cases
- Writing basic rules in Snort
- Installing and Configuring Snort
- Using Vim text editor
- Generating and logging alerts with Snort
- Viewing Snort logs in Wireshark
- Installing OpenSSH

### Tools Used

- Snort 2.9.20
- Oracle VirtualBox
- Vim
- Wireshark

### Environments

- Kali Linux 2025.4
- Windows 10 Pro (22H2)
- Ubuntu Desktop 24.04.3 LTS

## Steps

### Pre-requisites:

Create an Ubuntu desktop VM in VirtualBox that we will use to host Snort

Ensure the minimal hardware requirements are met for Snort by changing the settings in VirtualBox

Ensure that the server and other machines are on the correct NAT network in VirtualBox

<img width="627" height="505" alt="snort_use" src="https://github.com/user-attachments/assets/63fb84bf-ea1c-4ff6-95f9-1ce716b1c2af" />


*Network Diagram*

### Snort 2 IDS/IPS installation:

<img width="987" height="57" alt="Screenshot 2025-12-24 160813" src="https://github.com/user-attachments/assets/fbbf1874-08aa-4da2-8ee0-ad2055fb6a3c" />


*Ref 1: Before anything, it's a good idea to run "sudo apt-get update && sudo apt-get upgrade -y"*

This will check for new packages and install new package versions

Next, we will install Snort using "sudo apt-get install snort -y"

<img width="755" height="106" alt="Screenshot 2025-12-25 160144" src="https://github.com/user-attachments/assets/9e541306-efc4-4549-bffc-6bda5bce13c2" />


*Ref 2: After this, we will need to provide our local IP address range*

<img width="801" height="112" alt="Screenshot 2025-12-25 160108" src="https://github.com/user-attachments/assets/31a0efb5-3ac7-4101-aea0-c31525d4835f" />


*Ref 3: In this case, we can see by running "ip addr" that our local range is 192.168.25.0/24*

Enter the information and continue

<img width="868" height="239" alt="Screenshot 2025-12-28 153246" src="https://github.com/user-attachments/assets/9ba1e22c-8f96-49eb-9e68-b1d5cefa0453" />


*Ref 4: We can confirm installation and version with "snort --version"*

Now we will change our network interface into permisicuos mode

This will essentially allow our machine to receive all data on the network, not just information addressed to our NIC's MAC address

<img width="787" height="99" alt="Screenshot 2025-12-25 160752" src="https://github.com/user-attachments/assets/b2e396e2-38d4-42d0-9736-c2b485770d14" />


*Ref 5: Run "sudo ip link set enp0s3 promisc on"*

Note that individual interface names will be different

<img width="804" height="146" alt="Screenshot 2025-12-25 160853" src="https://github.com/user-attachments/assets/a25cbcee-3dc4-4ffb-8964-75b690151d44" />


*Ref 6: With "ip addr" we can  see that promiscuous mode is on*

<img width="571" height="299" alt="promisc" src="https://github.com/user-attachments/assets/3fa3cca7-d1e8-44a8-974e-14320f9eedd9" />


*Ref 7: We will also want to ensure that promiscuous mode is allowed within the network adapter settings in VirtualBox*

Run "sudo apt-get install vim -y" to ensure we can edit the Snort config file

To access the file, run "sudo vim /etc/snort/snort.conf"

<img width="525" height="87" alt="Screenshot 2025-12-25 162027" src="https://github.com/user-attachments/assets/5cbbdb16-9973-4218-8351-32431beffd7c" />


*Ref 8: Going through the file, we will change the $HOME_NET value to our default gateway address (192.168.25.0/24)*

exit vim with ":wq" (Write quit)

Snort now knows the network that we want to monitor

To test our configuration file, Snort actually has a built-in self-test mode

<img width="907" height="54" alt="Screenshot 2025-12-28 164128" src="https://github.com/user-attachments/assets/18920f0f-b67c-4d3e-a844-fd6e4500d0a6" />


*Ref 9: To do this, we will run "sudo snort -T -i enp0s3 -c /etc/snort/snort.conf"*

<img width="652" height="117" alt="Screenshot 2025-12-28 164528" src="https://github.com/user-attachments/assets/1f126bfb-74bc-4c43-94de-f9873a423233" />


*Ref 10: With a successful validation, we can now take a look at the sections above*

<img width="571" height="341" alt="Screenshot 2025-12-28 164558" src="https://github.com/user-attachments/assets/4c2104a5-46aa-40c8-b893-68ff5afc7989" />


*Ref 11: This section provides valuable information on the rules that were scanned*

### Writing rules in Snort:

To practice writing rules, we will first disable rules provided by Snort and the community

<img width="665" height="43" alt="Screenshot 2025-12-29 163124" src="https://github.com/user-attachments/assets/66b8d005-2f87-4585-abce-b2d27e742a36" />


*Ref 12: To easily do this, we will enable line numbers for our root user in Vim with "sudo vim /root/.vimrc"*

We will then add "set number" ENTER "syntax on"

<img width="654" height="301" alt="Screenshot 2025-12-29 163359" src="https://github.com/user-attachments/assets/2cb654b0-fdea-4751-97e7-bdadfff35c07" />


*Ref 13: When we open the config file again, we can now see that the lines are numbered*

<img width="310" height="53" alt="Screenshot 2025-12-29 164657" src="https://github.com/user-attachments/assets/514692bc-211d-46ad-b6cc-7ae7f124e38d" />


*Ref 14: We will now comment out all of the Snort/Community rules with ":597,717s/^/#"*

<img width="458" height="521" alt="Screenshot 2025-12-29 164821" src="https://github.com/user-attachments/assets/f58f90cf-ebdb-45b2-845a-7bd6f0bd0463" />


*Ref 15: We can now see that all of the rules are commented out*

Now run the self-test mode again

<img width="1213" height="169" alt="Screenshot 2025-12-29 165212" src="https://github.com/user-attachments/assets/c9edd6a8-0c9d-4fa9-9f71-b05f9570081e" />


*Ref 16: We can see that our commenting worked*

<img width="441" height="31" alt="Screenshot 2025-12-29 173836" src="https://github.com/user-attachments/assets/7af0a09d-5824-4517-9d97-d08adc20c60a" />


*Ref 17: Access the local rules file with "sudo vim /etc/snort/rules/local.rules"*

For proof of concept, let's create a simple rule that alerts when any ICMP traffic is identified

<img width="963" height="196" alt="Screenshot 2025-12-29 174153" src="https://github.com/user-attachments/assets/cb4f60ee-1867-4e86-a927-e109b30dc761" />


*Ref 18: In the local.rules file we will add "alert icmp any any -> $HOME_NET any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)*

### Running Snort and generating traffic:

We will now generate some alerts

In VirtualBox, create two other machines on the network

I will use Kali and Windows 10 because they already exist from a previous lab/project

Ensure that they are either using DHCP through VirtualBox or they are statically assigned to the network 192.168.25.0

For lab purposes, it makes sense to statically assign settings

<img width="688" height="235" alt="Screenshot 2026-01-01 191333" src="https://github.com/user-attachments/assets/3b0aa9f1-f107-44d3-85d8-bf9f6cd5ede7" />


*Ref 19: Kali IPv4 settings*

<img width="404" height="255" alt="netplan" src="https://github.com/user-attachments/assets/a0d945b5-c3f7-491a-9263-be59e9623fd4" />


*Ref 20: Ubuntu static configuration using netplan*

<img width="391" height="340" alt="windowsIP" src="https://github.com/user-attachments/assets/d09831c9-fd7b-4139-b39a-4bdc1f17677d" />


*Ref 21: Windows static configuration*

<img width="784" height="37" alt="Screenshot 2026-01-01 195156" src="https://github.com/user-attachments/assets/4111c8ab-35c5-4f52-9e1e-6f6a06358f0f" />


*Ref 22: With the other machines up and running, we will now start Snort with "sudo snort -q -l /var/log/snort -i enp0s3 -A console -c /etc/snort/snort.conf"*

We are running in Alert mode in quiet operation, specifying the log directory, the config file, and the interface

<img width="392" height="90" alt="Screenshot 2026-01-01 195432" src="https://github.com/user-attachments/assets/6a7645fd-3e6a-41de-bba5-eef9ee262307" />


*Ref 23: From our Windows machine, we will ping our Kali machine*

<img width="960" height="471" alt="Screenshot 2026-01-01 195545" src="https://github.com/user-attachments/assets/98a9dabf-71d3-4f21-98da-763ef8c74476" />


*Ref 24: We can now see the ping being detected by Snort, which is using our custom rule from earlier*

We can see the ICMP request and response

Now, let's write another rule using SSH

### Generating alerts with SSH:

<img width="616" height="204" alt="Screenshot 2026-01-02 175739" src="https://github.com/user-attachments/assets/8afe0eac-b220-409f-9348-793f6626ed43" />


*Ref 25: We can confirm that OpenSSH is installed on the Kali machine either by checking the /bin directory or by simply typing ssh*

<img width="378" height="368" alt="Screenshot 2026-01-02 180230" src="https://github.com/user-attachments/assets/007a4679-87e7-486d-8a6b-668ef3a5b5b0" />


*Ref 26: On the Windows machine, we can see under settings^system^optional features, that the OpenSSH client is installed*

<img width="978" height="220" alt="Screenshot 2026-01-02 184928" src="https://github.com/user-attachments/assets/6cc0188a-502f-4aba-9c2b-06d2e23b83b2" />


*Ref 27: Now that we have confirmed that OpenSSH is installed, add "alert tcp any any -> $HOME_NET 22 (msg:"SSH Authentication Attempt"; sid:1000002; rev:1;) to the local.rules file yet again*

<img width="841" height="466" alt="Screenshot 2026-01-02 184943" src="https://github.com/user-attachments/assets/b66da915-c62a-465a-a520-8c8b0e37b74a" />


*Ref 28: We can also use the web-based tool, Snorpy, to easily create rules*

Start Snort again with "sudo snort -q -l /var/log/snort -i enp0s3 -A console -c /etc/snort/snort.conf"

<img width="302" height="129" alt="SSH_start" src="https://github.com/user-attachments/assets/18902782-7cd8-4732-92c4-256814c92c9d" />


*Ref 29: Ensure that SSH is running on Kali by running "sudo systemctl start ssh"*

<img width="386" height="89" alt="Screenshot 2026-01-02 185641" src="https://github.com/user-attachments/assets/11d9fcee-4d01-4443-9368-6dbc37ea41b9" />


*Ref 30: Now we will make an SSH connection from the Windows machine to the Kali Machine*

<img width="1204" height="328" alt="Screenshot 2026-01-02 185831" src="https://github.com/user-attachments/assets/aa25cf23-a61c-4837-9f83-6c5e60e36c1b" />


*Ref 31: We can yet again see the alerts being generated from our rule in Snort*

### Viewing and using logging:

<img width="704" height="177" alt="Screenshot 2026-01-03 181844" src="https://github.com/user-attachments/assets/21aa5c82-2b94-4d8f-b198-16d3b4c71182" />


*Ref 32: All of the logs are saved under /var/log/snort*

Being that both of our rules are in alert mode, Snort basically logged a packet capture instead of just the rules created

We can see the various logs generated from our packet capture*

<img width="1213" height="146" alt="Screenshot 2026-01-03 184015" src="https://github.com/user-attachments/assets/6d42932a-0839-44ec-a0bc-3e20e43cdd31" />


*Ref 33: If we open the capture in Wireshark, we can actually view the traffic information from our ping earlier (I should note that this log contains all traffic traversing the network, similar to tcpdump)*

Although our ping is the only traffic on the network, if there were other traffic on the network, it would also appear in this capture, not just the alert we generated

<img width="1123" height="140" alt="Screenshot 2026-01-03 185116" src="https://github.com/user-attachments/assets/fe54dbde-4008-480d-a137-675e71fdd998" /> <img width="1137" height="35" alt="Screenshot 2026-01-03 185343" src="https://github.com/user-attachments/assets/c518f776-a95d-46b4-b8a4-ff3ed4ab16c6" />


*Ref 34: To log only the alerts generated and not all network traffic, simply change the alert mode to "fast" instead of "console"*

<img width="1040" height="69" alt="Screenshot 2026-01-03 185628" src="https://github.com/user-attachments/assets/9d5abb3d-6c31-4b30-8908-8bb35a7d85c6" />


*Ref 35: Now, if we generate alerts, we can see that they are logged into a file called alert within /var/log/snort*

<img width="1193" height="190" alt="Screenshot 2026-01-03 185718" src="https://github.com/user-attachments/assets/85b6fed7-57a7-4ea3-a9a9-25b170edbb96" />


*Ref 36: Viewing the alert file with nano, we can see the alert generated*

This is useful because logs can now be forwarded into a SIEM like Splunk for further analysis























