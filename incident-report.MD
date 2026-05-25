# Incident Report: Ubuntu SSH Failed Login Activity

## 1. Incident Summary

A simulated SSH authentication failure scenario was performed against the Ubuntu endpoint in the Wazuh SIEM home lab. Multiple failed SSH login attempts were generated using incorrect credentials and a non-existent user.

Wazuh detected the activity from the Ubuntu endpoint and generated alerts related to SSH authentication failure, repeated password failures, and brute-force-style behavior.

This activity was authorized and performed in an isolated local lab environment for learning and SOC analyst practice.

---

## 2. Environment

- SIEM: Wazuh
- Target Endpoint: Ubuntu Server 24.04 LTS
- Agent Name: ubuntu-endpoint
- Target IP: 192.168.20.131
- Source IP: 192.168.20.1
- Service: SSH
- Decoder: sshd
- Lab Network: VMware NAT

---

## 3. Alert Details

The most notable alert was generated after repeated failed SSH password attempts.

- Rule ID: 2502
- Rule Level: 10
- Rule Description: syslog: User missed the password more than one time
- MITRE Technique: T1110 - Brute Force
- Target User: ubuntuadmin
- Source IP: 192.168.20.1
- Affected Agent: ubuntu-endpoint

---

## 4. Timeline

1. SSH login attempts were initiated against the Ubuntu endpoint.
2. Incorrect credentials were entered multiple times.
3. A non-existent user was also used during testing.
4. The Ubuntu endpoint generated SSH authentication logs.
5. The Wazuh agent collected the logs and sent them to the Wazuh manager.
6. Wazuh generated alerts in the Threat Hunting module.
7. The alert details were reviewed, including source IP, target user, rule ID, rule level, and MITRE ATT&CK mapping.

---

## 5. Evidence

### SSH Failed Login Events

![Ubuntu SSH Failed Login Events](screenshots/07-ubuntu-ssh-failed-login-events.png)

The Wazuh Threat Hunting view shows multiple SSH authentication failure events from the Ubuntu endpoint.

### SSH Failed Login Alert Details

![Ubuntu SSH Failed Login Details](screenshots/08-ubuntu-ssh-failed-login-details.png)

The detailed alert shows repeated SSH authentication failures. The alert includes the target user, source IP, SSH decoder, rule level, and MITRE ATT&CK brute-force mapping.

---

## 6. Analysis

The activity indicates repeated failed SSH authentication attempts against the Ubuntu endpoint. Wazuh detected multiple SSH-related authentication failures and generated an alert with a rule level of 10.

The alert was mapped to MITRE ATT&CK technique T1110: Brute Force. This technique is commonly associated with attempts to guess, brute-force, or spray credentials against a target system.

In this lab, the activity was expected and authorized. In a real environment, this type of alert would require investigation to determine whether the source IP is trusted, whether the targeted account is valid, and whether any successful login occurred after the failed attempts.

---

## 7. Recommended Response Actions

Recommended response actions for this type of alert include:

- Review the source IP address of the failed login attempts.
- Confirm whether the activity was authorized or suspicious.
- Check for successful logins after the failed attempts.
- Review the targeted user account.
- Disable or lock the targeted account if unauthorized activity is confirmed.
- Enforce strong password policies.
- Restrict SSH access to trusted IP addresses.
- Consider enabling multi-factor authentication.
- Continue monitoring for repeated authentication failures.

---

## 8. Conclusion

Wazuh successfully detected SSH authentication failure activity from the Ubuntu endpoint and provided useful alert metadata, including the target user, source IP, decoder, rule level, and MITRE ATT&CK mapping.

This scenario helped practice SOC-style alert review, evidence collection, and basic incident analysis in a controlled home lab environment.