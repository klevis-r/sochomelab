# Lab 07 write-up: File Integrity Monitoring

## Objective

The objective for this lab is to create a FIM (File Integrity Monitoring) system that my agent will track. What this basically does is check when a file has been created, modified or deleted and alerts on it.

## Setting it up

The FIM settings go on the agent, which is company-srv01 as of now. The FIM rules themselves are already built into the manager, wazuh-server01, so the agent watches the files and the manager decides what's an alert. The following rules are pre installed:

- 554: File added
- 550: File modified
- 553: File deleted

The first thing I done after launching my VM's was check the FIM settings which were already being applied. The first thing I noticed was that the frequency was 43200, which is 12 hours. Frequency is how often FIM scans, meaning every watched folder was only being checked every 12 hours. None of the folders were being checked in real time, which means it could've taken up to 12 hours for an alert to fire.

<img src="images/image1.png" width="600" alt="Default FIM settings: frequency 43200, no realtime" />

Next I created a test folder so that I could test my FIM:

```bash
sudo mkdir -p /fim-test
sudo nano +114 /var/ossec/etc/ossec.conf
```

Sudo nano let me edit the FIM settings, and I added this line:

```xml
<directories realtime="yes" whodata="yes" report_changes="yes">/fim-test</directories>
```

The directory options I used are:

- realtime="yes" -> instant detection as soon as a file changes, instead of waiting for the 12 hour scan
- whodata="yes" -> records which user and program made the change. This needs auditd installed to work
- report_changes="yes" -> without report_changes, FIM would only be able to tell me that the file changed, and not what changed. It keeps a copy of the file so it can show exactly what was changed

I then restarted the agent so that my changes would apply. What I didn't notice was that the line had saved as /fim_test, with an underscore instead of a dash. This typo is why nothing worked later.

<img src="images/image2.png" width="600" alt="The line as it was saved: /fim_test, then the agent restart" />

## The first test: nothing happened

To test it, I made, changed and deleted a file in /fim-test, but nothing fired. I didn't know about the typo at the time, so I went on the agent to look for the alerts, but it came back with "no such file". That's because alerts.log only exists on the manager, not the agent.

<img src="images/image3.png" width="600" alt="alerts.log on the agent: No such file or directory" />

On the manager, the alerts only showed sudo and PAM (Pluggable Authentication Modules, the Linux login system). It did pick up my sudo commands on the test file, so the agent was sending logs fine, which most likely meant FIM just wasn't watching that specific folder.

<img src="images/image4.png" width="600" alt="Manager alerts: only sudo and PAM" />

Then for my last search, I searched the manager for only FIM alerts. Nothing showed up, which meant FIM wasn't firing at all.

## Finding the problem

The agent log said "Real-time file integrity monitoring started". It also warned that whodata couldn't start because auditd isn't running. This looked fine, but it only means the realtime feature has started. It doesn't say which folders are being watched.

<img src="images/image5.png" width="600" alt="ossec.log: whodata falls back to real-time because auditd is not running" />

The monitoring path lines show exactly what FIM is watching, and none of them were /fim-test. It was just the 6 defaults: /bin, /boot, /etc, /sbin, /usr/bin, /usr/sbin. The lines in this screenshot are from an older agent restart, before I added my line. The newer lines didn't have /fim-test either.

<img src="images/image6.png" width="600" alt="Monitoring path lines from an older restart: the 6 defaults" />

`sudo grep -n "fim-test" /var/ossec/etc/ossec.conf` should find the line with fim-test in the config, but nothing was returned. That meant fim-test was never written in the config. I checked the whole syscheck section to see how I'd written the line, and found out on line 116 fim-test was written as fim_test. The folder FIM was told to watch didn't even exist.

<img src="images/image7.png" width="600" alt="Line 116: fim_test instead of fim-test" />

## The fix

To fix it I ran:

```bash
sudo sed -i 's#/fim_test#/fim-test#' /var/ossec/etc/ossec.conf
sudo grep -n "fim-test" /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-agent
sudo grep -a "fim-test" /var/ossec/logs/ossec.log | tail -n 5
```

The sed command replaces the typo with fim-test, the grep checks line 116 is fixed, then I restarted the agent and checked its log. The log now had `Monitoring path: '/fim-test'`, which is the real proof that FIM is watching my folder. Looking back at it im pretty sure it was just easier to make a new file.

<img src="images/image8.png" width="600" alt="After the fix: Monitoring path '/fim-test'" />

## Proving it works

I reran the test on the agent:

```bash
echo "original" | sudo tee /fim-test/secret.txt
echo "tampered" | sudo tee /fim-test/secret.txt
sudo rm /fim-test/secret.txt
```

The first line creates the file, the middle line overwrites it, which is the tampering, and the last one deletes it.

<img src="images/image9.png" width="600" alt="The retest: create, overwrite, delete" />

Then I checked the manager:

```bash
sudo grep -a -E "File added to the system|Integrity checksum changed|File deleted" /var/ossec/logs/alerts/alerts.log | tail -n 20
```

All three FIM alerts fired:

- 554 (level 5) File added, from creating secret.txt
- 550 (level 7) Integrity checksum changed, from overwriting it. The file's hash changed, which means its contents changed
- 553 (level 7) File deleted, from rm

<img src="images/image10.png" width="600" alt="Rules 554, 550 and 553 all fired" />

A new file is level 5 because new files are pretty normal. A changed or deleted file is level 7 because it could mean someone tampered with or removed something that was already there.

## What's missing

whodata didn't work because auditd isn't installed on the agent, so Wazuh fell back to plain realtime. The alerts show what changed, but not which user or program did it. I'm planning to install auditd in Lab 07b.

## What I learnt

- "Real-time monitoring started" doesn't mean your folder is being watched, the Monitoring path line is the real proof
- The agent picks up the change, but the manager is what turns it into an alert and saves it, so always check alerts on the manager
- Always test with a real alert instead of trusting a status message
- One underscore cost me about 45 minutes. Next time I'll copy and paste paths instead of retyping them
