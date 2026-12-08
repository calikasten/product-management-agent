---
name: product-analytics-usage-report
description: Builds a rolling 6-week usage table showing how much time each customer account spends in a product (or one area of it) week by week, joined with a setup or onboarding metric, using the Pendo MCP server. Use when the user asks for weekly usage stats, account engagement, which customers are logging in, or a usage report for a set of accounts.
---
# **Purpose**
Shows whether the customers you care about are actually using the product, week by week, next to how far each has gotten with setup. The goal is to spot accounts that never logged in, spiked once and went quiet, keep coming back, or never finished onboarding.

## When To Use
Use when the user asks for weekly usage stats, a rolling usage table, account engagement, or which customers haven't logged in. Do not use for funnel, conversion, or retention-cohort analysis. Pendo has dedicated tools for those.

# **Overall Agent Process**
1. **Confirm Inputs:** the account list, the product scope in Pendo, the setup metric, and the time window.
2. **Resolve Pendo IDs:** look up the subscription, app, and product area through the Pendo MCP server. Never hardcode them.
3. **Compute Week Windows:** the 6 most recent complete Monday–Sunday weeks.
4. **Pull Weekly Usage:** one Pendo query per week, run in parallel.
5. **Join and Build the Table:** map Pendo accounts to the account list and add the setup metric.
6. **Check Zero-Usage Accounts:** decide between "never used it" and "used a different area."
7. **Write Takeaways:** 3–5 short bullets after the table.

## Specific Process Details

### 1. Confirm Inputs
Ask only for what's missing:
- **Account list:** the accounts to report on, e.g. paying customers, a pilot cohort, or a pricing tier. It can come from a database table, CRM export, spreadsheet, or a list the user pastes. Each account needs an identifier that matches Pendo's `accountId`. A CRM account ID is common, so ask which one if it's unclear.
- **Product scope:** the whole Pendo app, or one saved product area, e.g. the paid tier only, excluding a free tier.
- **Setup metric (optional):** one number per account that shows onboarding progress, e.g. items configured, integrations connected, or seats activated. Say exactly how it's counted. If a raw count includes suggestions or pending items, count only completed or approved ones.
- **Accounts to exclude:** internal, test, or demo accounts.

If the user has run this before, reuse the earlier answers. If they say it's for one organization's internal use, they can save those answers in a private copy of this skill. Don't put IDs into a shared or public version.

### 2. Resolve Pendo IDs
Use the Pendo MCP server's discovery tools instead of hardcoded IDs:
- `listAllApplications` finds the subscription ID and the app ID by app name.
- `listProductAreas` (with `search`) finds the product area ID if the scope is one area. If the areas aren't clear, `listPagesFeaturesAndEvents` (type `page`, filtered by `appId`) shows which pages belong to which area.
- `accountMetadataSchema` confirms which metadata field holds the account name or CRM ID, if the join key isn't `accountId` itself.

Authentication is handled by the MCP connection. Never ask for, store, or write API keys or tokens.

### 3. Week Windows
Use the **6 most recent complete Monday–Sunday weeks**, ending the Sunday before today. Leave out the current partial week. Label each column with its Monday date (e.g. "Nov 30"). If the user asks for a different number of weeks, adjust.

### 4. Weekly Usage Pulls
Make one `appUsage` call per week, with all calls in parallel:
- `subId`, `appId`: from step 2
- `productArea`: `["<product area ID>"]`, if scoped to an area
- `dateRange`: `{"type":"absolute","startDate":"<Monday>","endDate":"<Sunday>"}`
- `groupBy`: `"account"`
- `limit`: enough for every active account (up to 200; page with `offset` if `meta.hasMore` is true)

Use `rows[].totalTime.display` for each account's time. If an account is missing from a week's rows, it had no activity that week. Show that as "–".

### 5. Build the Table
Columns, in this order:

| Account | Segment/Tier | Setup Metric | <weekly columns, oldest → newest> | Period total |

- Sort by period total, highest first. Put zero-usage accounts last.
- Bold an account's peak week when it clearly stands out.
- Drop excluded accounts, and any Pendo account that isn't on the account list.
- **Shared accounts:** if several of the user's entities (e.g. brands or sub-products) map to one Pendo account, put them in one row, e.g. "Brand A, Brand B". Show their setup metrics split with " / " in the same order, and note that Pendo can't split their usage.
- If an account's Pendo name differs from the user's name for it, add the Pendo name in parentheses.

### 6. Zero-Usage Accounts
For each account with no time in the period, run `appUsage` with `accountId` over a longer window, e.g. year to date:
- Activity in the app but not in the scoped product area: check the other areas and report what they used instead (e.g. "free tier only").
- No activity in the app: run `listAccounts` in search mode with the account ID, selecting the account's last-visit field (`accountMetadataSchema` gives the field name). That shows whether they use other apps. Report "never opened <product>", with their last visit elsewhere if there is one.

### 7. Takeaways
Write 3–5 short bullets after the table. Look for:
- Accounts with zero usage, and whether that's "never" or "used something else"
- Spike-then-drop patterns vs. accounts that keep coming back
- High-value or early-access cohorts going quiet
- A low setup metric alongside low usage, which suggests onboarding is the blocker
- Holiday or event weeks that explain a dip

# **Final Instructions**
1. **Time metric:** Pendo `totalTime` is active time built from minutes with events, not wall-clock session length. Present it that way.
2. **Idle time:** Only session replay can show idle or stalled sessions, through activity percentage and inactivity in `sessionReplayList`. If replay isn't enabled for the app, say idle time can't be measured. Don't guess.
3. **No credentials or identifiers in output:** never write API keys or tokens into files, tickets, or messages. If the user shares the output externally, leave out internal account IDs.
4. **Output:** a markdown table in chat, unless the user asks for another format.
