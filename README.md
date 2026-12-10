# Ad Spend Alert

Problem it solves: Checking ad results and reporting them by hand takes time, and problems get noticed late.

Data that goes in: date, campaign name, daily budget, spend, leads

Alert when:
- Overspending: spend is more than 120% of daily budget
- No results: spend is at least 50% of daily budget and leads are 0
- Not delivering: spend is less than 50% of daily budget

Email goes to: marketing team

Email says: total spend, total leads, flagged campaigns, the reason and a recommended action

If the script fails: log the error, email me (not the team), and don't send a partial report. I then check the input and the log.
