# Lab 07b: File Integrity Monitoring on files an attacker would actually touch

## Objective

Lab 07 proved that FIM works, but only on an empty test folder, at the default level 7, and without showing who made the change. In this lab I pointed it at real high-value files on company-srv01, picked one of the checks on purpose, and wrote my own Wazuh rule that raises a level 12 alert when someone plants an SSH key or touches sudoers.

## What I watched, and why

| File | An attacker changes it to... | MITRE |
|---|---|---|
| `/etc/passwd`, `/etc/shadow` | add a user or change a password | T1136 Create Account, T1098 Account Manipulation |
| `/etc/sudoers`, `/etc/sudoers.d/` | give themselves root | T1548 Abuse Elevation Control |
| `/etc/ssh/sshd_config` | weaken SSH | T1556 Modify Authentication Process |
| `authorized_keys` (labadmin and root) | plant their own key so they can log back in without a password | T1098.004 SSH Authorized Keys |

## Setting it up

I backed up the configs first. Then I installed auditd on company-srv01, because whodata needs it to record who changed a file. After restarting the agent, the whodata warnings from Lab 07 were gone.

I added the targets to the agent's `ossec.conf` with `realtime="yes" whodata="yes"`. All 7 showed a `Monitoring path` line with `whodata` in the agent's log, which Lab 07 taught me is the real proof.

## Choosing the checks

I ran `sudo touch /etc/ssh/sshd_config`, which only changes the modified time and not the content. I predicted that it wouldn't fire. I was wrong: rule 550 fired at level 7 with `Changed attributes: mtime`. Because auditd was running, the alert also showed the user (labadmin) and the process (touch).

Then I added `check_mtime="no"` to that line and ran touch again. I predicted it would still fire, and was wrong again: nothing fired. Any `check_*` option you don't list is on by default, so you have to turn it off yourself.

Last, I added a `# test` line to the file. 550 fired because the size and hashes changed, and the alert showed the exact line that was added. So a real change still gets caught, without the noise from touch. I removed the test line afterwards.

## Writing the custom rule

Before writing the rule, I opened that alert's JSON in Discover to see where the file path is stored. The dashboard calls it `syscheck.path`, but in the rule itself the field is called `file`.

<img src="images/image1.png" width="600" alt="The sshd_config alert JSON: syscheck.path, the diff and mode whodata" />

I then edited `/var/ossec/etc/rules/local_rules.xml` on wazuh-server01, the manager. My first tries put the new rule inside rule 100100, which is the wrong place, and had typos in them. I threw those away without saving. A new rule needs its own group after the last `</group>`.

<img src="images/image2.png" width="600" alt="A failed try: the new rule sits inside rule 100100" />

The next version was in the right place, but I saved it with 3 typos and the manager failed to restart. That means one bad rules file takes the whole manager down, so there are no alerts at all until it's fixed.

<img src="images/image3.png" width="600" alt="The rule with typos, and wazuh-manager failing to restart" />

I found the cause with `sudo tail -n 20 /var/ossec/logs/ossec.log`. It gave me the file, the line number and the problem: `Element 'fieldname="file"' not closed. (line 23)`. It should've been `field name`, with a space.

<img src="images/image4.png" width="600" alt="ossec.log: XML error in local_rules.xml, line 23" />

It took another failed restart to get all of the typos out. This is the finished rule:

```xml
<group name="fim_custom,">
 <rule id="100200" level="12">
  <if_sid>550,554</if_sid>
  <field name="file">authorized_keys|/etc/sudoers</field>
  <description>Important file changed: $(file)</description>
  <group>persistence,</group>
 </rule>
</group>
```

- `if_sid` means it only runs on top of rule 550 (file modified) or 554 (file added)
- `field name="file"` checks the path for `authorized_keys` or `/etc/sudoers`
- `level="12"` raises it above the default level 7

<img src="images/image5.png" width="600" alt="The finished rule 100200 in its own group" />

The manager came back as active (running).

<img src="images/image6.png" width="600" alt="wazuh-manager active (running) with the new rule" />

## Attacking it

On company-srv01 I did two things an attacker would do to keep access. I planted a fake SSH key, which is just text and not a real key, and created a user called backdoor:

```bash
echo "ssh-ed25519 FAKEKEY attacker@attacking" | sudo tee -a /home/labadmin/.ssh/authorized_keys
sudo useradd backdoor
```

My prediction was that the backdoor user would fire level 12 and the key would stay at level 7.

<img src="images/image7.png" width="600" alt="Planting the fake key and creating the backdoor user" />

## Results

**The planted key fired my rule:** `Rule: 100200 (level 12) -> 'Important file changed: /home/labadmin/.ssh/authorized_keys'`. The size went from 0 to 39, so the file was empty before.

<img src="images/image8.png" width="600" alt="Rule 100200, level 12, fired on authorized_keys" />

**The backdoor user only got the default alert:** rule 550, level 7, on `/etc/passwd`.

<img src="images/image9.png" width="600" alt="Rule 550, level 7, on /etc/passwd after useradd" />

I had my predictions the wrong way round. Rule 100200 only matches `authorized_keys` and `/etc/sudoers`, and `useradd` changes `/etc/passwd`, which isn't in it.

## Cleaning up

I removed the fake key and deleted the user, then checked that both were gone. Both checks came back empty.

<img src="images/image10.png" width="600" alt="Cleanup: fake key and backdoor user removed" />

## What's missing

- **A detection gap:** creating a user is a common way to keep access, but it only rates level 7 here. The next step is to cover `/etc/passwd` with a level 12 rule as well.
- **No "who" on the last two alerts:** both said `Mode: realtime` instead of whodata, so they don't show who made the change. It worked on the sshd_config tests, so I still need to find out why.

## What I learnt

- To predict which rule fires, read what the rule matches, then ask which file the command actually changes
- When a service won't start, read its own log. It can give you the file, the line and the cause
- One typo in a rules file stops the manager, so check the manager's status after every rule change
- Field names in the dashboard aren't always the same as the ones used in rules
