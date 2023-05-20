This document explains how RP2040 Project Template security issues are handled by the development team (RP2040 Project Template being the code hosted on the `tomas-pecserke/rp2040-project-template` [Git repository][repo]).

## Reporting a Security Issue

If you think that you have found a security issue in RP2040 Project Template,
don't use the bug tracker and don't publish it publicly.
Instead, all security issues must be sent to **rp2040-template+security@pm.me**.
Emails sent to this address are forwarded to the team private mailing-list.

The following issues are not considered security issues and should be handled as regular bug fixes
(if you have any doubts, don't hesitate to send us an email for confirmation):

- Any security issues found in debug tools that must never be enabled in production.
- Any fix that can be classified as security hardening.

In any case, the team has the final decision on which issues are considered security vulnerabilities.

## Security Bug Bounties

RP2040 Project Template is an Open-Source project where most of the work is done by volunteers.
We appreciate that developers are trying to find security issues in our project and report them responsibly,
but we are currently unable to pay bug bounties.

## Resolving Process

For each report, we first try to confirm the vulnerability.
When it is confirmed, the core team works on a solution following these steps:

1) Send an acknowledgment to the reporter;
2) Work on a patch;
3) Get a CVE identifier from [mitre.org](https://cveform.mitre.org/);
4) Write a security announcement for the project [discussions] page about the vulnerability.
   This post should contain the following information:
    - a title that always include the "Security release" string;
    - a description of the vulnerability;
    - the affected versions;
    - the possible exploits;
    - how to patch/upgrade/workaround affected applications;
    - the CVE identifier;
    - credits.
5) Send the patch and the announcement to the reporter for review;
6) Apply the patch to all maintained versions of the project;
7) Release new versions for all affected versions;
8) Publish the post on the project [discussions] page (it must also be added to the `Security Advisories` category);

> Releases that include security issues should not be done on Saturday or Sunday, 
> except if the vulnerability has been publicly posted.

> While we are working on a patch, please do not reveal the issue publicly.

> The resolution takes anywhere between a couple of days to a month depending on its complexity
> and the coordination with the downstream projects (see next paragraph).

## Collaborating with Downstream Open-Source Projects

As RP2040 Project Template aims to be used by many Open-Source projects,
we standardized the way the RP2040 Project Template security team collaborates on security issues with downstream projects.
The process works as follows:

1) After the RP2040 Project Template security team has acknowledged a security issue,
   it immediately sends an email to the downstream project security teams to inform them of the issue;
2) The RP2040 Project Template security team creates a private Git repository to ease the collaboration on the issue
   and access to this repository is given to the RP2040 Project Template security team,
   to the RP2040 Project Template contributors that are impacted by the issue,
   and to one representative of each downstream projects;
3) All people with access to the private repository work on a solution to solve the issue via pull requests,
   code reviews, and comments;
4) Once the fix is found, all involved projects collaborate to find the best date for a joint release
   (there is no guarantee that all releases will be at the same time but we will try hard to make them at about the same time).
   When the issue is not known to be exploited in the wild, a period of two weeks is considered a reasonable amount of time.

The list of downstream projects participating in this process is kept as small as possible
in order to better manage the flow of confidential information prior to disclosure.
As such, projects are included at the sole discretion of the RP2040 Project Template security team.

As of today, the following projects have validated this process and are part of the downstream projects included in this process:

-

> If you believe your project should be on the list, send a message to RP2040 Project Template to **rp2040-template@pm.me**.

## Issue Severity

In order to determine the severity of a security issue we take into account the complexity of any potential attack,
the impact of the vulnerability and also how many projects it is likely to affect.
This score out of 15 is then converted into a level of: Low, Medium, High, Critical, or Exceptional.


### Attack Complexity

*Score of between 1 and 5 depending on how complex it is to exploit the vulnerability.*

- 4 - 5 Basic: attacker must follow a set of simple steps
- 2 - 3 Complex: attacker must follow non-intuitive steps with a high level of dependencies
- 1 - 2 High: A successful attack depends on conditions beyond the attacker's control.
  That is, a successful attack cannot be accomplished at will, but requires the attacker
  to invest in some measurable amount of effort in preparation or execution against the vulnerable component
  before a successful attack can be expected.

### Impact

*Scores from the following areas are added together to produce a score.
The score for Impact is capped at 6. Each area is scored between 0 and 4.*

- Integrity: Does this vulnerability cause non-public data to be accessible?
  If so, does the attacker have control over the data disclosed? (0-4)
- Disclosure: Can this exploit allow system data (or data handled by the system) to be compromised?
  If so, does the attacker have control over modification? (0-4)
- Code Execution: Does the vulnerability allow arbitrary code to be executed on an end-users system,
  or the server that it runs on? (0-4)
- Availability: Is the availability of a service or application affected?
  Is it reduced availability or total loss of availability of a service / application?
  Availability includes networked services (e.g. databases) or resources such as consumption of network bandwidth,
  processor cycles, or disk space. (0-4)

### Affected Projects

*Scores from the following areas are added together to produce a score.
The score for Affected Projects is capped at 4.*

- Will it affect some or all using a component? (1-2)
- Is the usage of the component that would cause such a thing already considered bad practice? (0-1)
- How common/popular is the component? (0-2)
- Are a number of well-known open source projects using RP2040 Project Template affected that requires coordinated releases? (0-1)

### Score Totals

- Attack Complexity: 1 - 5
- Impact: 1 - 6
- Affected Projects: 1 - 4

### Severity levels

- Low: 1 - 5
- Medium: 6 - 10
- High: 11 - 12
- Critical: 13 - 14
- Exceptional: 15

## Security Advisories

Check the [Security Advisories][security-advisories] discussion category
for a list of all security vulnerabilities that were fixed in RP2040 Project Template releases.

[repo]: https://github.com/tomas-pecserke/rp2040-project-template
[discussions]: https://github.com/tomas-pecserke/rp2040-project-template/discussions
[security-advisories]: https://github.com/tomas-pecserke/rp2040-project-template/discussions/categories/security-advisories