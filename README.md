# Wazuh-to-Network-Appliances-via-Port-514


## Step 1. Open your WAZUHv2

<img width="1068" height="673" alt="image" src="https://github.com/user-attachments/assets/f87d054d-9338-4b08-a21d-f1343edcf929" />

Right click then Start Up Guest

<img width="493" height="441" alt="image" src="https://github.com/user-attachments/assets/d4f546cc-537c-44eb-b20e-e63eb7142180" />

Wait until the loading screen is finally at the CLI

<img width="1920" height="1012" alt="image" src="https://github.com/user-attachments/assets/bd32e686-f131-489f-bccf-0df97422fb19" />

## Step 2: Configure ossec.conf

Enter this command to check your IP
<img width="889" height="243" alt="image" src="https://github.com/user-attachments/assets/4f768f5c-622f-48b5-9359-388266fad7de" />

```jsxip a```

You should be able to see your IP Address, which is 208.8.8.x
<img width="889" height="243" alt="image" src="https://github.com/user-attachments/assets/1290c622-2209-4f58-a2ef-62a49dba0bf1" />
Once done, open your SecureCRT
<img width="768" height="719" alt="image" src="https://github.com/user-attachments/assets/add91e3c-367e-42a5-a674-72abdf39c99f" />
On your top left, click the lightning button or pres Alt+Q
<img width="974" height="561" alt="image" src="https://github.com/user-attachments/assets/95d69c25-205a-410e-8fca-c334d34a41ab" />

Put the IP Address from your Wazuh Server, since my IP Address is 208.8.8.222 I’ll put 208.8.8.222 then connect

username is root then password is C1sc0123 then enter
<img width="389" height="397" alt="image" src="https://github.com/user-attachments/assets/67d76020-fea5-477d-976c-394c2f59f719" />

Once you’re in your Wazuh again via SSH, enter this command

```jsx
sudo nano /var/ossec/etc/ossec.conf
```

Inside the ossec.conf file do a Ctrl+W and type <ossec_config> then hit enter

<img width="863" height="508" alt="image" src="https://github.com/user-attachments/assets/78a7d4bb-db35-4b79-94b5-7c27d65b786a" />

<img width="868" height="485" alt="image" src="https://github.com/user-attachments/assets/4c37b575-0c35-4805-ae4d-657e4ac0c9f8" />

It will highlight the first <ossec_config>, do Ctrl+W and press enter again

You should be here once doing Ctrl+W, it should look like this.

<img width="1911" height="915" alt="image" src="https://github.com/user-attachments/assets/b08f6bb3-7aaf-4497-a3a1-7703df7b480f" />

change the <remote> configurations to this exact same one

<img width="598" height="244" alt="image" src="https://github.com/user-attachments/assets/979ada5d-cc86-4702-923e-a07fa0c492ad" />

Once done, Ctrl+O to save then Ctrl+X to exit.

## Step 3: Configure or Double Check your Virtual Network Editor

Go back to your VMware then Edit>Virtual Network Editor and make sure VMWare8 is set to NAt and the local DHCP service is checked.

<img width="603" height="529" alt="image" src="https://github.com/user-attachments/assets/a02abd37-e08d-4737-8435-d090c7fa49e8" />

Go to your VMWare again and choose CSR1000V or “Router then Power>Start Up Guest ”

<img width="489" height="426" alt="image" src="https://github.com/user-attachments/assets/5068b3c8-66ac-4040-95a6-cd1104694921" />

Once started copy and paste this configuration on your router VM

```jsx
username admin secret pass

line vty 0 4
 login local
 transport input ssh

configure terminal
interface g1
 ip address 208.8.8.220 255.255.255.0
 no shutdown
 exit

configure terminal
logging on
logging trap informational
logging source-interface GigabitEthernet1
logging host 208.8.8.222 transport tcp port 514
end

configure terminal
! Log every command entered in privilege EXEC mode (level 15)
archive
 log config
  logging enable
  logging size 200
  hidekeys
  
  login on-failure log
login on-success log
```

## Step 4. Verify your Connection using IP and Ports
Ping your Router from Wazuh VM to verify the connection

```jsx
ping 208.8.8.220
```

Then check your port if it’s LISTENING

```jsx
sudo ss -tulpn | grep 514
```

If it’s LISTENING, Wazuh is listening to port 514.

Enter this command on your Wazuh

```jsx
sudo /var/ossec/bin/wazuh-verify-agent-conf
```

if it gives no output, ossec.conf works.

Now go to your SecureCRT, enter these credentials and connect
<img width="397" height="393" alt="image" src="https://github.com/user-attachments/assets/fa52ba0a-1fa0-4130-bf68-ff749b1b8420" />

If this appeared, just click OK, then enter your username and strictly put wrong credentials as an act of bruteforce. 

<img width="386" height="252" alt="image" src="https://github.com/user-attachments/assets/4b459cfc-dba7-4b0d-b108-947be6d631e0" />

## Step 5: Check your Wazuh Dashboard

Once done, website and enter the IP Address of your Wazuh. 

https://<IP_ADDRESS_HERE/

<img width="1919" height="1080" alt="image" src="https://github.com/user-attachments/assets/aaf5c086-235b-48a9-8838-a7bfe6277cf8" />

Once inside, the credenials are

admin

C1sc0123..

Go to threat hunting

<img width="1909" height="956" alt="image" src="https://github.com/user-attachments/assets/3bdb1eae-fcd2-4528-939c-fed86bc624ae" />

Click Events

<img width="1911" height="876" alt="image" src="https://github.com/user-attachments/assets/28438155-cbe8-4878-8893-14e7cd9cb9c3" />

These logs should appear

<img width="1913" height="859" alt="image" src="https://github.com/user-attachments/assets/4c0a4be5-3d97-4b25-abfe-c97fe1454b6e" />


<ossec_config>

<localfile>
<log_format>journald</log_format>
<location>journald</location>
</localfile>

<localfile>
<log_format>audit</log_format>
<location>/var/log/audit/audit.log</location>
</localfile>

<localfile>
<log_format>syslog</log_format>
<location>/var/ossec/logs/active-responses.log</location>
</localfile>

<remote>
<connection>syslog</connection>
<port>514</port>
<protocol>tcp</protocol>
<allowed-ips>208.8.8.0/24</allowed-ips>
<local_ip>0.0.0.0</local_ip>
</remote>

<wodle name="fortigate-api">
<disabled>no</disabled>
<interval>5m</interval>
<url>https://208.8.8.221/api/v2/log/</url> <api_key>5t68cjdkfbsGnn643Qdy31j8Qxfdw3</api_key>
</wodle>

</ossec_config>








