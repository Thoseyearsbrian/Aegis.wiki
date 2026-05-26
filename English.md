# English

The English documentation entry for the Aegis Wiki.

This documentation is used to organize Aegis usage instructions, configuration logic, rule modules, and frequently asked questions. The Wiki does not replace the repository README, but serves as supplementary documentation that is easier to read and extend.

## Project Overview

A personal digital firewall ruleset for Surge, helping users achieve precise local traffic identification and classification on iOS and macOS, and define traffic policies according to their own needs.

In Aegis, rules are not responsible for directly intervening in communication behavior. They are used to identify, classify, and structurally present communication behavior.

A rule match only indicates that the communication has been identified. It describes the type and behavioral characteristics of the traffic, but does not itself make a risk judgment.

Whether a policy should be enabled, how traffic should be routed, and whether further restrictions are needed are always decisions controlled by the user.

## Quick Links

- [Quick Start](Quick-Start)
- [Rule Modules](Rule-Modules)
- [Routing Policy](Routing-Policy)
- [Important Notes](Important-Notes)
- [Special Thanks](Special-Thanks)
- [Disclaimer](Disclaimer)
- [License](License)
- [FAQ](FAQ)

## Final Note

Aegis is not a “solution”, but an attempt. It tries to answer not “whether something should be blocked”, but “whether you know what is happening”.

In an environment where security issues are becoming increasingly complex and automated decision-making is becoming more common, Aegis has always believed that:

Everyone should have the right to understand and control their own network traffic.

Understanding is the premise for users to regain a sense of security.

Aegis is merely one attempt in this exploration.

The final choice always belongs to the user.