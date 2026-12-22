# Lab 06: Verifying SSH brute-force detection and auto-blocking the attacker (Wazuh active response)

## 1. Goal
In Lab 05b, I couldn't find the source IP of the attack, which in a real setting would cause significant issues in situations like brute force attacks, where you have to know the attacker's IP in order to block it. Originally, this lab was going to be about extracting the IP from the logs, so that I could automatically block these IPs. However, upon coming back to this problem the next day, Wazuh had already extracted `data.srcip` as well as escalated the brute force to a level 10 alert, which carried the IP. So the first part of Lab 06 ended up being verification that this worked, and the second part was the actual build: automatically blocking the attacker when this level 10 alert fires.

## 2. Lab setup

| Machine | IP | Network | Role |
|---|---|---|---|
| Kali | 192.168.10.142 | attacker-net | Attacker (ssh, hydra) |
| OPNsense | .1 on each network | all three | Firewall between the networks. A temporary pass rule lets Kali reach company-srv01 on SSH (TCP 22) |
| company-srv01 | 192.168.20.161 | company-net | Victim. Runs the Wazuh agent, and its own firewall (`iptables`) does the blocking |
| wazuh-server01 | 192.168.20.130 | company-net | Wazuh manager: decodes the logs, runs the rules, raises the alerts and orders the block |
| siemview | 192.168.30.186 | analyst-net | Analyst desktop, used to view the Wazuh dashboard |

## 3. Part A: checking the detection chain

First thing I had to learn when going back into "fixing" the srcip that wouldn't show was the difference between a normal alert and an aggregate alert.

**Normal alert:** This would be something like a level 5 alert. It reads 1 event, for example: 1 failed login. By itself, it's just noise and is better off just left as a log.

**Aggregate alert:** This would be something like a level 10 alert. It watches other alerts and fires off based on patterns. For example, rule 5712 fires when there are 8 or more of rule 5710 (a failed login for a user that doesn't exist) from the same source IP within 120 seconds. In this example it's working off of frequency + timeframe + the same source IP and turning it all into 1 actionable alert.

The original premise from Lab 05b was that the SSH brute force was flagged, but Wazuh was unable to pull the srcip from the `sshd-session` log lines. `sshd-session` is the program name in these log lines: OpenSSH 9.8+ starts a separate `sshd-session` process for each SSH connection. From these logs however I was only able to see the agent IP line.

After powering on my VMs, I went on the Wazuh dashboard to see if my logs from the last session were there. However, these were outdated and the last event that was opened was a rootcheck, which wasn't SSH. So I went on Kali and ran a brute force.

<img src="images/image1.png" width="600" alt="Discover: the newest event was a rootcheck (rule 510), not SSH" />

My first attempt failed as there wasn't a password prompt. The connection wasn't established, so it just hangs. This was because in my last session, I'd disabled the firewall rule which allowed Kali to reach company-srv01 on SSH (port 22).

<img src="images/image2.png" width="600" alt="Kali: ssh hangs, no password prompt" />

I went on the OPNsense firewall dashboard, went to rules and re-enabled the rule which let Kali access SSH. I reran `ssh attacker@192.168.20.161`. This time however, it worked. I opened Wazuh again, added the `full_log` column and searched for `full_log: "Failed password"`.

<img src="images/image3.png" width="600" alt="OPNsense: the SSH pass rule for Kali (192.168.10.142 to 192.168.20.161, ssh) re-enabled" />

<img src="images/image4.png" width="600" alt="Kali: password prompt, Permission denied 3 times" />

<img src="images/image5.png" width="600" alt="Discover with the full_log column" />

Upon selecting one of the alerts, I noticed that a single failed login showed `data.srcip: 192.168.10.142`, the attacker's IP, extracted. There was nothing to fix. In Lab 05b I had been reading `agent.ip` (192.168.20.161, the victim server where the agent runs) instead of `data.srcip` (192.168.10.142, the attacker).

<img src="images/image6.png" width="600" alt="A single failed login: data.srcip = 192.168.10.142 (attacker)" />

<img src="images/image7.png" width="600" alt="Hydra from Kali: 15 SSH login tries" />

<img src="images/image8.png" width="600" alt="data.srcip (attacker, 192.168.10.142) next to agent.ip (server, 192.168.20.161)" />

<img src="images/image9.png" width="600" alt="Each failed login on its own: rule 5710, level 5" />

<img src="images/image10.png" width="600" alt="rule.level &gt;= 10: the aggregate alerts, including 5712" />

<img src="images/image11.png" width="600" alt="A level 10 alert carrying data.srcip = 192.168.10.142" />

## 4. Part B: building the auto-block

Goal for today: when rule 5712 fires, Wazuh should automatically block the attacker's source IP for 10 minutes, instead of someone having to manually do it.

Building the auto blocker:

Wazuh active response has two parts. The command block defines the name and the response (the executable to run). The active-response block triggers that response based on the rule. They're linked by the name: the active-response block calls the command by its name, `firewall-drop`.

Before I built the auto blocker, I decided to back up the config through `sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak-20261124`. This was just in case I'd made a typo or misconfiguration, or I just had to come back to it.

The active-response block I set in `/var/ossec/etc/ossec.conf` on **wazuh-server01** (the manager):

<img src="images/image12.png" width="600" alt="The active-response block in ossec.conf on wazuh-server01" />

`command` is just the name of the response (`firewall-drop`) I'll be setting. `location` is which machine is doing the blocking. Because the attack hit the server, and the agent is on the server, I have to set it to `local`. `rules_id` is the rule ID that triggers it. 5712 is the brute force aggregate. `timeout` is the set time that the attacker will be blocked for. Here I set it to 600 seconds, which is 10 minutes, as I wanted before.

This rule will act on the host firewall (`iptables`) on company-srv01, not on OPNsense.

## 5. Test and results

### 25 Nov: first test

I ran hydra on Kali (which is brute force software), with 15 password tries, to test these new configurations. My first attempt had a typo, but my next one worked fine.

<img src="images/image13.png" width="600" alt="Hydra: invalid target, then missing password file" />

<img src="images/image14.png" width="600" alt="Hydra: 15 tries, 0 valid passwords" />

I checked my Wazuh dashboard, which showed that rule 5712 (level 10, frequency 8) had fired. The manager then told the agent on company-srv01 to block the attacker, and `wazuh-execd` on the agent ran `firewall-drop`.

<img src="images/image15.png" width="600" alt="Discover: rule 5712, level 10, at 11:02:23" />

Then I ran `sudo tail -n 10 /var/ossec/logs/active-responses.log`. In this log, it showed that the source IP was 192.168.10.142, which showed that the drop rule was being applied to the Kali PC and rule 5712 was triggered.

<img src="images/image16.png" width="600" alt="active-responses.log: firewall-drop 'add' for 192.168.10.142, rule 5712" />

Then, on the Ubuntu server, I ran `iptables -L -n`. It showed 2 DROP lines for 192.168.10.142, which is the real proof the attacker was being dropped.

<img src="images/image17.png" width="600" alt="iptables: 2 DROP lines for 192.168.10.142" />

Hydra still ended up finishing, with 0 passwords, but took 36 seconds instead of the previous 4 seconds I had from a previous attempt. That 4 second run was from before I'd built the block. The hydra time on its own isn't proof though, so the drops and the "add" in the log are the real proof, not how long hydra took.

Then, I wanted to check that the expiry worked. After waiting 10 minutes, I checked the log again with `sudo tail -n 4 /var/ossec/logs/active-responses.log`. This log shows that the drop ended about 600 seconds after the add. `iptables` also no longer shows any DROP lines.

<img src="images/image18.png" width="600" alt="iptables -S after expiry: no DROP lines" />

<img src="images/image19.png" width="600" alt="active-responses.log: 'delete', about 600 seconds after the add" />

### 28 Nov: retesting

When starting my next lab, I wanted to retest if the dropping still worked. I ran hydra on Kali, which finished in about 4 seconds. Nothing was blocked. I opened company-srv01 and ran `iptables -S`, and saw that it only showed ACCEPT policies, which meant that the block rule wasn't working. The next thing I checked was if the dashboard picked up rule 5712. It showed nothing, so my next instinct was to check if the company-srv01 agent had any events. I searched for `agent.name:company-srv01`, which showed nothing. There was definitely something wrong with the agent, but I had no clue what it was. To confirm if the agent was running or not, on company-srv01, I ran `sudo systemctl status wazuh-agent --no-pager`, which shows whether the agent is active or not. Somehow, the status showed that the agent was in fact active. I didn't know what to do here through guides, so I had AI assistance. I ran `sudo tail -n 15 /var/ossec/logs/ossec.log`, which showed "Unable to connect to enrollment service ... 1515" and "Unable to connect to ... 1514/tcp: Transport endpoint is not connected". This basically told me that the agent running does not mean that the agent is also reporting.

<img src="images/image20.png" width="600" alt="Agent active (running), but ossec.log: unable to connect to the manager on 1514/1515" />

On the Wazuh server, I ran `systemctl status wazuh-manager`. This showed failed: "wazuh-apid did not start correctly", a boot-time failure. I couldn't find the cause, so I just restarted the service. I ran `sudo systemctl restart wazuh-manager` and `systemctl status wazuh-manager`, which this time showed active (running). On company-srv01, the agent's ossec.log then showed "Connected to the server".

<img src="images/image21.png" width="600" alt="wazuh-manager: Active: failed, wazuh-apid did not start correctly" />

<img src="images/image22.png" width="600" alt="wazuh-manager restarted: active (running)" />

To test if the auto-block worked again, I ran hydra on Kali again, which this time timed out in 36s. I checked the proof on company-srv01 using `sudo iptables -S`, which thankfully showed that the packets were in fact dropped. The firewall-drop script adds the drop rule to both the INPUT and the FORWARD chains.

<img src="images/image23.png" width="600" alt="Agent connected again, and iptables -S: DROP on INPUT and FORWARD for 192.168.10.142" />

### 29 Nov: re-block test, proven end to end

This test will be a test for the full auto-block system I implemented. The intended results will be:
detect -> block -> auto-expiry (for when it gets blocked. I might configure it to also permanently block when there are too many attempts from the same IP, as well as impossible logins, which are logins from geographic locations which are unrealistic.)

Before touching the attack, I went back over the previous day's problem. The agent couldn't connect because the manager had failed when it booted, and I never found out why it failed. To be safe, I decided to always start the VMs in this order and check the manager first:
wazuh-server01, leave it for 2 minutes, check the system status and it must read as active.
Then, I started company-srv01.
The day before, the services for the agent were up, but its log showed that it was unable to connect to the enrollment service, which runs on the Wazuh manager.

<img src="images/image24.png" width="600" alt="wazuh-server01 started first: wazuh-manager active (running)" />

<img src="images/image25.png" width="600" alt="Then company-srv01: wazuh-agent active (running)" />

After checking the status, I ran an attack from Kali:
`seq 1 15 > /tmp/pw.txt && hydra -l attacker -P /tmp/pw.txt ssh://192.168.20.161`

<img src="images/image26.png" width="600" alt="Attack 1 from Kali: hydra, 15 tries" />

Checked if it got dropped on company-srv01:
`sudo iptables -S | grep 192.168.10.142`

<img src="images/image27.png" width="600" alt="iptables: DROP on INPUT and FORWARD for 192.168.10.142" />

Checked the log. There was a `"command":"add"` which was carrying id 5712 and srcip 192.168.10.142. This was proof that the attacker was dropped by the rule.

<img src="images/image28.png" width="600" alt="active-responses.log: 'add' at 12:21:12 with rule 5712 and srcip 192.168.10.142" />

When reading the hydra outcome, I thought that hydra timing out in 4s meant that the block was working. This was backwards. 4s was the fast unblocked finish, the blocked signature is 36s. When the block lands in the middle of the run, the tries that are left hang until they time out. On the first attack, hydra finished in 4 seconds even though the log shows the block was added, so the duration proved nothing. The proof was iptables: the drop and the log add were shown, so time doesn't actually mean anything sometimes.

I confirmed the detection on the SIEM dashboard. `rule.id: 5712` had 2 hits at level 10.

<img src="images/image29.png" width="600" alt="Discover: rule.id 5712, 2 hits, level 10" />

Next thing to test was the auto-expiry. I waited 10 minutes after running hydra to test if the auto-block rule would automatically be lifted. I had to check the active-responses.log, which showed `"command":"delete"`, and `iptables -S | grep 192.168.10.142`, which came back as empty. The block was lifted and there wasn't a permanent lockout.

<img src="images/image30.png" width="600" alt="active-responses.log: 'delete' at 12:31:13, and the iptables grep comes back empty" />

<img src="images/image31.png" width="600" alt="Attack 2 after the expiry: hydra takes 35 seconds (07:36:03 to 07:36:38 on Kali's clock)" />

<img src="images/image32.png" width="600" alt="After attack 2: the DROP lines are back, so the block re-arms after it expires" />

## 6. Mistakes and what I learned

I learnt to always back up a config before changing it. In Part B I first typed the active-response block inside a comment, where Wazuh would've ignored it. I caught it before saving, but the backup was there if I needed to go back. I also learnt how to restart the Wazuh manager when it fails, and that the Wazuh server should be the first thing online.

## 7. What I would do next

In a later lab, I want to create a rule that blocks for unusual hours as well as geolocations.
