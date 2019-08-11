# Database planning

This is not the definite way the database will be shaped. Just the plan at the moment.

## Moderation Table

 * ID
 * reporting-user-id
 * offending-user-id
 * Offending-thing (profile,content,etc.)
 * nature-of-offense (breach TOS, spam, fake, scam, crime, abuse, etc.)
 * Date
 * Moderator-Outcome (default:pending) (pending,warned,closed-not-offence,account-closed)

## Moderation Notes

 * ID
 * Moderation-id
 * moderator-id
 * date
 * comment
 * [[action]]