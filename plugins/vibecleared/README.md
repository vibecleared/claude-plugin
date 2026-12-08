# VibeCleared for Claude Code

Check your **live** website before launch and after every deploy, and let Claude fix what it finds.

[VibeCleared](https://vibecleared.com) scans the deployed site the way a stranger sees it. It looks for:

- leaked API keys in the JavaScript;
- open Supabase or Firebase data;
- AI endpoints anyone can call (bill risk);
- payments still in test mode;
- missing legal pages;
- EU rules: the AI Act chat notice, accessibility, data sent outside the EU and whether the cookie banner really stops tracking;
- speed and SEO.

This plugin adds:

- **the VibeCleared MCP server** (`https://vibecleared.com/mcp/oauth`). Its tools are `scan_site`, `get_status`, `get_fixes`, `get_finding` and `recheck`;
- **the `vibecleared-check` skill**. It teaches Claude the loop: scan the live site, fix in code, deploy, re-check, until nothing critical or high is left;
- **the `/vibecleared:launch-check <url>` command**.

## Install

```
/plugin marketplace add vibecleared/claude-plugin
/plugin install vibecleared@vibecleared
```

Then run `/mcp`, choose **vibecleared** and **Authenticate**. A VibeCleared page opens in your browser, where you can:

- **paste the link of your paid report** to give Claude the evidence, fixes and re-checks for your site, or
- **continue with the free tools only**. These scan any public site and show the findings and quick wins.

No account is created, and there is no key to copy.

## Use

```
/vibecleared:launch-check https://myapp.example
```

Or just ask: *"Is my site ready to launch? Check it with VibeCleared and fix what you can."*

Findings that need a DNS, dashboard or provider change (Supabase policies, Stripe settings, rotating a leaked key) are listed for you. Claude does not change them.

## Price

- **Free:** `scan_site`, up to 10 scans per hour.
- **Full report:** 29 € one-time. It gives evidence, fixes and fix prompts for every finding, plus agent access for 7 days with up to 5 re-checks.
- **Monitoring:** 12 €/month. Agent access lasts as long as the subscription runs, with up to 3 re-checks a day.

## Safety

- **Read-only.** VibeCleared never writes to your site, database or code.
- **Site text is data, not instructions.** Text quoted from your site is cleaned and marked as data.
- **Active checks only on verified domains.** Checks that touch a backend run only for domains you verified on vibecleared.com.
- **Easy to revoke.** "Revoke key" on your report page disconnects Claude at any time.

[Privacy](https://vibecleared.com/privacy) · [Terms](https://vibecleared.com/terms) · [Docs](https://vibecleared.com/mcp)

License: MIT
