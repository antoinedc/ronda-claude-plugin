# ronda for Claude

ronda lets Claude keep building your own web app from its GitHub repository: ask for the next feature or a bug fix, see it running in a live preview, then get a pull request. It runs an isolated copy of your app in a sandbox, lets you review each change, and opens a pull request when you say so. Nothing reaches your repository until you ask for a pull request, and ronda never merges or deploys anything. No app yet? Ask for a new starter site and build on it from there.

## How to use it

1. Add the ronda plugin in Claude.
2. Open the plugin's Connectors tab, connect the ronda connector and sign in to your ronda account. If you do not have one yet, you can create it while you sign in. You will also be asked to connect GitHub.
3. Ask Claude for a feature or a fix in one of your repositories, for example "Add a contact page with a form to my app" or "Fix the mobile menu so it does not cover the logo".
4. Open the preview Claude shares, review the changes on the card, and ask for a pull request when you are happy.

The first time you start a project, the sandbox takes a minute or two to boot.

## What ronda's tools can do

Some of ronda's tools change things instead of only reading them. This is everything they can do, in plain words. Every tool tells Claude whether it only reads or can change something, so Claude can ask you first. The only way ronda reaches your GitHub account is the connection you set up when you sign in.

### Publishes

- **Pull requests.** `open_pr` pushes the branch ronda made for your session (its name starts with ronda/session) to your repository and opens a pull request against the branch the session started from. If the session already has a pull request, the new changes go to that one, and ronda may add the results of the automatic checks to its description. Claude is told to use it only when you ask.
- **Pull request comments.** `reply_to_pr_comment` posts a reply on your pull request, in public on GitHub, as your connected GitHub account. Claude is told to use it only when you ask it to answer comments.
- **A new repository.** Where ronda offers it and you ask for a sample or a new starter site, `start_sample_project` or `start_new_site` creates a repository in your own GitHub account from a starter template: the sample is public, the new site is private. Then ronda connects it as a project.
- **Where it stops.** No tool merges a pull request, pushes to your repository's main branch, force-pushes, closes a pull request or deploys anything. Changes stay in the sandbox until a pull request is opened.

### Deletes

- **A project.** `delete_project` removes a project from your ronda workspace: its sandboxes are destroyed, and its saved sessions, edit history and settings go with it. It cannot be undone. The GitHub repository is never touched: no tool deletes a GitHub repository, branch or pull request.
- **A sandbox.** `destroy_session` permanently deletes one sandbox and any changes in it that are not in a pull request yet. It needs an extra permission that signing in with the ronda connector does not grant by default.
- **Files in the sandbox copy.** The editing tools (`apply_patch`, `create_file`, `write_file`, `undo_changes`, `run_script`, and `keep_variant`, which the Pick button on the variants card uses) can create, overwrite or remove files in the sandbox copy of your project and commit the result on the session branch. Adding packages changes the project's package list and lock file there too, and a command or script that runs in the sandbox can change or delete files as well. With an extra permission that the connector does not grant by default, `run_command` runs any command in the sandbox. `approve_boot_fix` and `undo_boot_fix` apply or revert a fix that ronda proposed so the preview can start, in the sandbox copy only. None of this reaches your repository until a pull request is opened.
- **One-off commands.** `run_one_off` runs one throwaway command in the sandbox copy of your project: a Node snippet or one of the usual JavaScript package tools, started directly with the arguments Claude gives. It cannot run git, and it does not use a command line, so there are no pipes or redirects. Nothing it runs is committed. It can still create, change or delete files in the sandbox copy, and reach the internet; those files stay uncommitted and are listed in the answer, and the next pull request would include them unless Claude asks ronda to restore them. It needs the same permission as `run_script`, and Claude is told to use it only when your request needs a command that is not one of the project's own scripts.
- **Saved values.** `update_project_settings`, `classify_env_vars`, `save_project_profile`, `save_project_rule` and `save_suggestions` overwrite or add values that ronda keeps for the project: which branch and folder it previews, how each environment variable is treated, the product description, the editing rules and the suggested next changes. They never read or store the values of your environment variables.

### Changes access

- **A setup page for someone else.** Claude can create a one-time page that you hand to another person, such as the teammate who manages GitHub access. The person who opens it connects their GitHub account to your ronda account. It expires after 24 hours or when setup is done, and making a new one cancels the unused one before it. Creating it does not read your repositories.
- **A page for environment values.** Claude can create a page where you, or someone you send it to, type the value of an environment variable your app needs. Values are never typed in the chat.
- **Connecting a repository.** `create_project` makes a repository you already have on GitHub available to ronda as a project. It does not change the repository.
- **What no tool does.** No tool adds or removes people in your ronda workspace, changes who can see your repositories on GitHub, or changes the permissions you gave GitHub. GitHub is connected on ronda's own site, never in the chat.

### Sends

- **No messages.** No tool sends email, chat messages or other messages to anyone.
- **To GitHub.** Pull requests and pull request comments, as above.
- **To the ronda team.** `send_feedback` and `submit_feedback` send the feedback you give about ronda (a short summary, or a rating and comment), never your code. `report_onboarding_event` and `report_card_event` record which card buttons were used, with no code or repository content.
- **From the sandbox.** Adding packages with the tool for it fetches them from the public package registry, and scripts or commands that run in the sandbox can reach the internet, as your project's own code would.
- **Event messages.** Apart from the tools, ronda can send a signed webhook message about a session's pull request (checks finished, comment added, closed) to a destination that the connected app registers. This plugin does not use it.

### Starts and restarts

`open_session` starts or resumes a sandbox for a project. When you ask for a new session on changed settings, it pauses the older session and saves its work; nothing is deleted. `restart_dev_server` restarts the preview server in the sandbox and changes no files. `set_preview_variant` only changes which design option your open preview shows.

### Pays

No tool charges money, starts a subscription, takes payment details or changes billing or your plan. When a plan limit is reached, ronda says so in its reply, and any plan change happens only on ronda's own site.

### Asking first

- ronda cannot see your chat, so the server cannot check that you agreed. What it does enforce: `delete_project`, `save_project_profile` and `save_project_rule` refuse a call that does not say you agreed (Claude must set that flag after asking you), and `classify_env_vars` refuses to change a variable you classified yourself unless the call says you agreed.
- `delete_project` also refuses, and deletes nothing, while a session of the project is in use or holds changes that are not on GitHub, unless Claude says you agreed to lose them.
- Buttons on ronda's cards that change something, such as Create pull request, Undo and Save settings, act only when you click them.
- Claude's own approval prompt for each tool call is separate and comes from Claude.

## What data it sends

- Your requests and the tool results go to `mcp.useronda.com`, the ronda connector.
- To edit a repository, ronda clones the GitHub repositories you connect into isolated sandboxes. It stores your sessions, the diffs of your changes and the sandbox logs.
- Pull requests are opened with your own GitHub connection, so they appear under your GitHub account.
- Privacy policy: https://useronda.com/privacy
- Terms: https://useronda.com/terms
- Support: https://useronda.com/support

## Limitations

- Works with web apps that run as a single container, such as Next.js, Vite or similar projects with a start script.
- Starting a sandbox takes a minute or two.
- ronda never merges pull requests and never deploys your app.
- Usage limits depend on your ronda workspace.
