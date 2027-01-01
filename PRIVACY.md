# Privacy

LBF Tools collect **nothing**. There is no telemetry, no analytics, no usage statistics, no account of ours and no server of ours.

## Network access

These programs do not transfer any information to other networked systems unless you ask them to. Only these features do:

| Tool | When | What goes where |
|---|---|---|
| **LBF Mail** | While you have a mail account set up | Your sign-in and your messages go to the mail servers of that account, and to no one else. Browser sign-in also contacts Google or Microsoft. Your provider's privacy policy applies, for example [Google's](https://policies.google.com/privacy) or [Microsoft's](https://privacy.microsoft.com/privacystatement) |
| **LBF Mail** | When you click *Show pictures from the web* | The pictures of that message are loaded from the sender's servers, which can tell them that and where you read it. Until then, such pictures stay blocked |
| **LBF Find** | When you choose the web search in the launcher | Your browser opens [DuckDuckGo](https://duckduckgo.com/privacy) with the text you typed |
| **LBF Hub** | When you click *Get it…* | Your browser opens the tool's page on GitHub |

Links that you click open in your browser. No tool looks for updates by itself. Files you keep on network drives or in folders
that another program syncs travel as with any other program.

To stop it: remove the account in LBF Mail, and don't use the other features. They do nothing by themselves.

## What is stored on your PC

- Settings are stored in `%APPDATA%\LBF\`, data in `%LOCALAPPDATA%\LBF\`. In portable mode, both are in the `data` folder next to
  the program. Each tool's README says how to remove them.
- Crash reports are written to `%LOCALAPPDATA%\LBF\<tool>\crashes\`. They are never uploaded; you can choose to attach one to a
  GitHub issue.
- Tools that see sensitive data (clipboard history, typing tools, recordings, mail) describe in their README what they store and
  where. Keystrokes are never stored.
