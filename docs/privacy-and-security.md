# Privacy and security

RouteMe is described as a private university transport platform that uses community membership controls and location-sharing features. Location data can be sensitive, so privacy and security need ongoing review.

## Project-described safeguards

- Community access requires an invitation code, a community password, and administrator approval.
- Community passwords are described as stored using salted hashes rather than plaintext.
- Student GPS sharing is described as voluntary and explicitly started by the contributor.
- Contributors can stop sharing.
- Community Admin GPS sharing takes priority over student volunteer sharing.

## Public repository rules

Never commit:
- API keys, access tokens, passwords, or invitation codes.
- Firebase service-account credentials or private configuration.
- Android signing keys or keystore passwords.
- User records, private logs, or real location histories.
- Screenshots containing personal or sensitive information.

## Before public deployment

Document and verify:
- What location and account data is collected.
- Why each data item is needed.
- Who can view live and historical location information.
- How long data is retained and how it is deleted.
- How users can join, leave, and stop location sharing.
- How administrators' access is controlled and audited.
- How users can report privacy or security concerns.

This document is a project checklist, not a claim that the deployed app has undergone an independent security or privacy audit.
