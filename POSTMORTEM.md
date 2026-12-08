POSTMORTEM.md
# Postmortem - Knight Capital Group (2012)

## 1. Incident Summary
- *Date:* August 1, 2012
- *System Affected:* Knight Capital Group's automated stock trading system (SMARS)
- *Real-World Impact:* Knight Capital lost $440 million in just 45 minutes due to erroneous stock trades. The company almost went bankrupt and was later acquired. It affected the US stock market and the trust of investors in automated trading.

## 2. Root Technical Cause
The root cause was a deployment failure and reuse of old code.

Knight Capital deployed a new version of its trading software to 8 servers, but one server was missed. That one server still had an old, unused feature called "Power Peg" that was supposed to be removed 8 years ago.

When the new code was activated, it accidentally triggered the old Power Peg code on that one server. The old code started buying and selling millions of shares automatically, without any limit.

The problem was:
1. Manual deployment - a technician manually deployed to servers one by one, so one was missed.
2. No proper version control check - there was no automated way to confirm that all servers had the same version.
3. Dead code was left in the system - old code that should have been deleted was still there.

## 3. Violated Software Attributes & Ethics

*Violated Software Attributes:*
- *Dependability:* The system was not reliable. It failed and caused massive financial loss instead of operating safely.
- *Maintainability:* The code was hard to maintain because old, dead code was left inside it for 8 years.
- *Efficiency:* The system was not efficient because it executed wrong trades that wasted money and resources.

*Violated ACM/IEEE Code of Ethics Principles:*
- *1. Public Interest / Public Safety:* Engineers should avoid harm to others. The failure caused harm to the company, investors, and the market.
- *2. Professional Competence:* Engineers should ensure their work is properly tested and deployed. The deployment was not properly verified.
- *3. Honesty and Disclosure:* The company should have had proper safeguards and disclosed risks of automated trading.

## 4. Preventive Controls
At least two engineering or version-control safeguards that could have prevented the failure:

1. *Automated Deployment and Version Control Check:*
   Use an automated deployment tool (like CI/CD) that deploys the exact same version to all servers at the same time. Before trading starts, the system should automatically check that all servers have the same Git commit version. If one server has a different version, trading should not start.

2. *Remove Dead Code and Code Review:*
   Delete all old, unused code from the repository. Use Git to track changes and require code review and testing before merging. A reviewer would have noticed that the old Power Peg code was still present.

3. *Kill Switch and Trading Limits:*
   Add a safety limit that automatically stops trading if the system makes too many trades in a short time. This would have limited the loss from $440 million to a much smaller amount.