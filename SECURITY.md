# Security

Report a vulnerability in Realmkeeper to **security@oak9.digital**. A person reads every
message.

Include what you can of:

- the Realmkeeper version — it is in the jar's name, `realmkeeper-26.x-<version>.jar`
- the Keycloak version and the database
- what an attacker needs — network position, which Keycloak role, which realm — and what
  they get
- the steps, or a proof of concept
- **whether you know it is being exploited.** That starts a 24-hour clock on our side; see
  [Actively exploited vulnerabilities](#actively-exploited-vulnerabilities).

No encryption key is published for this address yet. If the details should not travel in the
clear, send a first message without them and we will agree a channel.

There is no bounty. Good-faith research — against your own installation, stopping at what
demonstrates the problem, reported here before it is published anywhere — is not met with
legal action.

## Three clocks, and whose each one is

A report starts the first, confirmation the second, and exploitation the third. They run
alongside each other; none replaces another.

| Clock | Starts at | What happens |
|---|---|---|
| **The reporter's** | your report | Acknowledged by a person within two working days. Assessed — confirmed or not, and a severity — within five. Coordinated disclosure: 90 days from the report is requested, less where a fix ships sooner. |
| **Licence holders'** | confirmation | Notified within 24 hours, the assessment within 72 hours, a fix or documented mitigation within 14 days — as their Agreement states. |
| **The regulator's** | knowing it is exploited | The Cyber Resilience Act's reporting ladder, [below](#actively-exploited-vulnerabilities). |

Working days are Croatian working days. Oak 9 Digital is one person, in Zagreb, on Central
European Time.

## Fix times, by severity

Severity is the CVSS 4.0 base score, published with the advisory.

| Severity | Score | Fixed release |
|---|---|---|
| Critical | 9.0–10.0 | within 7 days of confirmation |
| High | 7.0–8.9 | a documented mitigation within 14 days, a fixed release within 30 |
| Medium, low | below 7.0 | the next release |

A fix is a new release. Every release is a free download for every user, licensed or not:
what is paid for is the licence file, never the update.

## Which versions get fixes

The current and the previous minor release of Realmkeeper, on every Keycloak minor the
[compatibility grid](docs/COMPATIBILITY.md) lists. One jar covers a whole Keycloak major, so
taking a fix never means moving to another Keycloak minor.

A release leaves support when the second minor after it ships, and the notes of the release
that retires it say so.

## Advisories

Every confirmed vulnerability is published as a security advisory on
[github.com/Oak9Digital/realmkeeper-dist](https://github.com/Oak9Digital/realmkeeper-dist),
where the releases are, whatever its severity, and linked from the notes of the release that
fixes it. The reporter is credited unless they ask not to be.

Realmkeeper never contacts us, so we cannot see who runs it. Watching that repository's
releases is how an installation without a licence hears. Licence holders are also told
directly, at the contact named when their licence was issued.

## Actively exploited vulnerabilities

From 11 September 2026 the Cyber Resilience Act —
[Regulation (EU) 2024/2847](https://data.europa.eu/eli/reg/2024/2847/oj), Article 14 —
requires Oak 9 Digital, as Realmkeeper's manufacturer, to report an actively exploited
vulnerability in it, and any severe incident affecting its security, to the CSIRT designated
as coordinator for Croatia and to ENISA, through ENISA's single reporting platform:

| | Actively exploited vulnerability | Severe incident |
|---|---|---|
| Early warning | within 24 hours of becoming aware | within 24 hours of becoming aware |
| Notification | within 72 hours | within 72 hours |
| Final report | within 14 days of a fix or mitigation being available | within one month of the notification |

The users affected, and where appropriate every user, are told through the routes under
[Advisories](#advisories), with what to do about it.

## Scope

**Ours:** the provider jar and the interface it serves, the offline reader, the licence tool,
the licence file format and its verification, and the documentation, where following it as
written leaves an installation exposed.

**Keycloak's:** Keycloak itself. Report it to the Keycloak project under
[its own policy](https://github.com/keycloak/keycloak/security/policy). Realmkeeper runs
inside Keycloak, so a finding can be both; if you are not sure, send it here and we will pass
the Keycloak half on privately.

What would matter most, given what the product is:

- one realm's administrator reading or restoring another realm's history
- a restore that writes something its plan did not name
- a stored payload that carries a secret — Realmkeeper holds none, and
  [SECRETS.md](docs/SECRETS.md) says what it removes
- script running in the interface from anything a realm administrator can type
- a licence file accepted without our signature
- anything in Realmkeeper that stops Keycloak starting, or stops somebody logging in
