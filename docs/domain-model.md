# Domain Model

## User
Represents a registered account holder.

Owns:
- one Profile
- many Sessions
- many Opportunities
- many Applications
- many MessageRequests


## Profile
A public creative identity owned by one User.

Rules:
- One user owns one primary profile in v1.
- Profiles use coarse location only.
- Profiles can be hidden/removed through moderation status.


## Opportunity
Shared model for gigs and casting calls.

Types:
- gig
- casting_call


## Application
Simple expression of interest from a user/profile to an opportunity.
