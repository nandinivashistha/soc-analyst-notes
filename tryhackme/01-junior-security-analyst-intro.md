# Junior Security Analyst Intro (TryHackMe SOC Level 1)

**What this room was about:**
A simulated day as a junior security analyst, going through alerts and tasks.

**What a junior analyst does day to day:**
- Monitors alerts that come in
- Decides if an alert is real or a false alarm
- Escalates serious ones to a senior analyst

**What I learned:**
- **True positive:** A login attempt came from a location where the organisation has no office, and the source was a Tor exit node. Hiding behind Tor plus an unexpected location made it a critical alert that needed escalation.
- **False positive:** Failed logins on an automated service account. IT had rotated its password the day before, and some scripts were still using the old one. It looked suspicious but was harmless once I checked the context.

**Key takeaway:** An alert alone doesn't tell you much. You need context (location, known IPs, recent changes, who owns the account) to decide.
