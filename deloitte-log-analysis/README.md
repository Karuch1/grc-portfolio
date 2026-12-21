# Web Log Analysis: Investigating an Alleged Breach

**Source:** Deloitte Cyber job simulation on Forage, Log Analysis task, December 2026. This is a job simulation, not a certification or client work.

## The task

A news publication revealed private information about production problems at Daikibo, which raised concern that its manufacturing status dashboard had been breached. I had two questions to answer:

1. Could the alleged breach have come from an attacker on the internet?
2. Which user ID in `web_activity.log` shows suspicious requests?

The dashboard does not poll for or push updates, so a person has to refresh the page to see new machine statuses. A normal visit runs in this order: login, page resources, then API requests for machine statuses.

## What I did

1. Checked the source IP addresses to judge where the activity came from.
2. Grouped requests by `authorizedUserId`.
3. Compared the time gaps between API calls to separate human browsing from automation.
4. Checked response codes and logins for the suspicious account.

## What I found

The log holds 1,920 requests (2,150 lines) from 77 user IDs, dated 25 to 29 June 2021. Times below are UTC.

The suspicious account was `mdB7…Q1Z` at `192.168.0.101`.

- It logged in at 16:14 on 25 June, loaded the dashboard and made queries that looked manual.
- From 17:00:48 it sent 29 batches of four wildcard API calls (`meiyo`, `seiko`, `shenzhen`, `berlin`), exactly 3,600 seconds apart, with no page resources.
- The first 7 batches succeeded. The next 17, from 00:00:48 to 16:00:48 on 26 June, returned `401 UNAUTHORIZED` (68 requests), but the calls kept coming.
- A new login from the same address followed at 16:04 on 26 June, and the last 5 batches succeeded.
- I found this repeating fixed interval in no other user ID.

One thing I could not explain: `mdB7…Qej` at `192.168.0.41`, an ID differing only in its last three characters, shows a first session identical to the suspicious account's, to the second. It did not repeat the hourly calls.

## My conclusion

The pattern looks like an automated script using an internal account. The new login, after which the calls succeeded again, suggests that someone, or the script itself, restored its access. The log does not show which, or who was behind it.

The dashboard is hosted on Daikibo's intranet, and authorised users outside the network are meant to connect through a VPN. Every address in the log is also internal. Together, these indicate that an attacker could not have reached the dashboard directly from the public internet. They do not rule out an outside attacker who got in through the VPN or a compromised internal device.

## What I recommend

1. Identify the account owner and confirm whether the hourly job is authorised.
2. Preserve the logs, then review the device at `192.168.0.101`.
3. Reset the account credentials and end its active sessions.
4. Alert on API calls that repeat at fixed intervals or keep returning 401.
5. Check the near-identical session at `192.168.0.41`.

## What I learned

Comparing the time gaps between requests helps separate automated activity from a person browsing.
