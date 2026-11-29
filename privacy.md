# Paper Trail: Privacy Policy

Effective date: 29 November 2026
Provider: Akshara Manoj ("we"). Contact: akjmanoj24@gmail.com

Paper Trail is an Atlassian Forge app that compares GitHub pull requests with Jira work items and can record the results in Confluence.

## 1. What the app reads

- From GitHub: pull requests of the repository you configure (number, title, description, branch names, state, merge time, author username and type, link) and some commit messages.
- From Jira: project keys; work item keys, statuses, types and labels; available status changes; links on work items; whether you are an administrator.
- From Confluence: the list of spaces you can see.

## 2. What the app stores

- Your GitHub token, in Forge secret storage.
- Repository names, project keys and scan settings, including any GitHub usernames you choose to skip.
- Up to 20 recent scans per project: time, the Atlassian account ID of the person who ran it, the repository name, counts, and findings (explanation text, pull request number and link, work item key, status, confidence and any exception reason).
- Exceptions: the reason you write, the account ID of who accepted it and when, and, if removed, who removed it and when.
- Up to 50 recent changes per project made through the app: the change, work item, pull request, account ID and time.

Text you type, such as exception reasons, is stored as written. Do not enter sensitive information.

## 3. How data is used

Only to find and show gaps, perform actions you request, and create reports you request. The app has no advertising, analytics or AI features, and we do not sell data.

## 4. Where data goes

- The app runs on Atlassian Forge and uses Forge storage.
- Requests to GitHub carry your token, the repository name and pull request numbers. The app does not send Jira or Confluence data to GitHub.
- After you confirm, a pull request title and link can be added to a Jira work item, or a work item's status changed.
- After you confirm, a Confluence page is created with the repository name, project key, findings, exception reasons, recorded changes and mentions of the people involved. Anyone who can view that space can read it.
- The app has no server of ours and no feature that sends stored data to us. Technical logs, containing project keys and error messages, can be viewed by us through Atlassian's developer tools.

Atlassian and GitHub handle data under their own terms and privacy policies.

## 5. Who can see data in the app

Jira administrators only. A daily scheduled job can scan configured projects with the app's own access; findings about work items the viewer cannot see are filtered from history.

## 6. Retention and deletion

- Older scans and change entries are removed as the limits above are reached.
- Exceptions and settings remain until the app is uninstalled. There is currently no button to delete them or the token.
- Atlassian states that Forge-hosted storage is retained for 28 days after uninstallation.
- You can revoke the token at any time in GitHub.
- Jira links, status changes and Confluence pages remain in your site after uninstallation.

## 7. Your requests

To ask about, correct or delete personal data, contact akjmanoj24@gmail.com or your site administrator. Because we cannot open your site's storage from the app, some requests may require your administrator to act.

## 8. Changes

We will post updates on this page with a new effective date.
