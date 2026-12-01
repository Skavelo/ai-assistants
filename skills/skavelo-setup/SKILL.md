---
name: skavelo-setup
description: Set up Skavelo in a web app from start to finish, from the codebase. Creates the agent, adds the app and its docs, gets the test account through a link, adds the widget and its settings to the code, creates lookups, actions and walkthrough offers, starts learning and drafts suggestions. Use when someone wants to set up, add or install Skavelo in their app, including when they have no Skavelo account yet.
---

# Set up Skavelo in this app

Skavelo is an AI guide for web products. It learns the app on its own, answers users' questions inside it, shows them the steps on their own screen, and with skills reads and changes their own data after they approve.

Work through the steps in order. Tell the person in a line what you're doing at each step, and finish with the summary in step 10.

## 1. Connect

Call `list_agents`. If the Skavelo tools aren't available, tell the person to connect Skavelo to you (the address is `https://api.skavelo.com/mcp`) and come back. The first time, a browser window opens: they sign in, or create a free account there, and approve the connection. Only a person can do this part.

If `list_agents` returns an agent for this app (same address), use it and skip to step 3, creating only what's missing.

## 2. Read the app and create the agent

From the codebase, work out:

- **The product's name**, as its users know it.
- **Its live address**, from deploy settings (Vercel, Netlify, Fly, Railway, Docker, CI files), environment examples, the README or `package.json`. Skavelo learns from the live app, so this must be reachable on the internet. If you only find localhost, ask the person for the live or staging address. If the app isn't deployed anywhere yet, say Skavelo can learn it once it is, do steps 5 and 6 now, and stop there.
- **The sign-in page's address**, if users sign in.
- **Its help docs or developer docs**, if it has any (a help center, a docs site, docs in the repo that are published somewhere).

Confirm the name and live address with the person in one message, then `create_agent`. Call `set_allowed_sites` with the live address and `http://localhost:*`, so the widget also works in local development, plus any staging address you found.

## 3. Add the websites

`add_website` with kind `app` for the live app, and kind `docs` for each published docs site. Don't add the same docs twice under two addresses.

## 4. The test account

If users sign in, Skavelo needs a test account to learn the screens behind the sign-in. Call `get_test_account_link` with the app website's ID, and the sign-in page if you found it, and send the person the link. They only type the email and password there. **Never ask for a password in the chat**: they type it into Skavelo on that page.

Tell them what makes a good test account: made for Skavelo, an admin or owner role, the app's own setup finished, and a few sample items of each main kind, in each state (one active, one paused). Skavelo blocks every change while it learns, so the sample data isn't altered.

Carry on with steps 5 and 6 while they do it. Check `list_websites` for `login.hasPassword` before step 8.

If the app only offers Google sign-in or magic links, Skavelo can't sign in. Suggest turning on email and password sign-in for one test user (in Supabase, under authentication providers), and say their users can keep signing in as they do now.

## 5. The code

1. Find the framework, the root layout or component, whether it renders on the server, how users sign in and where their data comes from (the app's own API, Supabase, Firebase).
2. Add the widget once, at the root. Use the package manager the project already uses.
   - React: `@skavelo/sdk`, wrap the app in `<SkaveloProvider agentId="…">` from `@skavelo/sdk/react`.
   - Next.js App Router: the same provider in a `'use client'` component rendered by the root layout.
   - Vue, Nuxt, Svelte, Angular: `Skavelo.init({ agentId })` once in the browser; `destroy()` when the root unmounts.
   - Server templates or plain HTML: `<script src="https://cdn.skavelo.com/skavelo.js" defer></script>` before `</body>`, then `Skavelo.init({ agentId })` on `DOMContentLoaded`.
3. Tell Skavelo who's signed in: `Skavelo.identify({ id, name, email, plan, role })` with the fields the app has, or `user={{ id, plan }}` on the provider. If the app has its own server code, sign the ID there as `userHash` with the `SKAVELO_IDENTITY_SECRET` environment variable; never put the secret in browser code or commit it. An app on Supabase or Firebase with no server code of its own leaves `userHash` out; don't edit Supabase's or Firebase's own services.
4. If the browser reads data from another address with a token, as Supabase and Firebase apps do, pass `actions: { baseUrl, headers }` with the current access token. For Supabase: the project URL, and headers `apikey` (the public anon or publishable key) and `Authorization: Bearer <token from supabase.auth.getSession()>`. Never the service role key.
5. Find where the app creates its main things and pick up to 3 a new user does first. Right after each succeeds, add `Skavelo.event('<thing>_created')` (or `event` from `useSkavelo()`).
6. If the app sets a Content-Security-Policy, allow `https://api.skavelo.com` in `connect-src`, and `https://cdn.skavelo.com` in `script-src` with the script tag.

Change nothing else. Reference: https://help.skavelo.com/llms.mdx/docs/installing/install-the-widget/content.md and https://help.skavelo.com/llms.mdx/docs/installing/lovable-and-supabase/content.md

## 6. Lookups and actions

`list_skills` first, and skip anything that already exists.

- **Lookups:** up to 5 API routes the app's own pages call to read the signed-in user's records, for the questions users ask most. `create_skill` with kind `lookup`, method `GET`, the path with `{placeholders}`, a description saying what the data contains and which questions it answers, and an example in each input's description. For Supabase: `/rest/v1/<table>?select=<columns>` with filters in the path, like `status=eq.{status}`.
- **Actions:** up to 3 common changes to one record, like changing a status or sending a reminder. One action per kind of change: a single "Change a project's status" with the status as an input, not one action per status. For each that needs an ID, make sure a lookup finds the record by name. Never delete data, take payments or change billing.

If the app has an OpenAPI file, `preview_skills_from_openapi` gives a head start.

## 7. Learning

Once the test account is in (or right away, if the app has no sign-in), `start_learning`. It takes a few minutes. Check `get_learning_status` now and then, not in a tight loop. If it reports pages it couldn't reach, tell the person what to add to the test account (usually sample items, or finishing the app's own setup).

## 8. After learning

- **Walkthrough offers:** for each event from step 5, `list_walkthroughs` and look for the next task a user would do. If one fits, `create_walkthrough_offer` with trigger kind `event`, the event's name, and a short invitation like "Your project is saved. Want me to show you how to add tasks?".
- **Suggestions:** `draft_suggestions`, then `set_suggestions` with the two or three the person picks.

## 9. Leave it for the team to check

Everything you created starts switched off. Don't switch on actions or offers: the team checks them in the Skavelo dashboard. Lookups only read, so switch them on with `update_skill` only if the person asks.

## 10. Tell them

- Which files you changed, and the events you added.
- The agent, websites, lookups, actions and offers you created, and that they're switched off until checked in the dashboard.
- Whether learning finished, and anything it couldn't reach.
- What's left for them: deploy the code, copy the identity secret from Settings if you added `userHash`, and check and switch on what you created.
- How to check it: run the app, and the widget's button appears in the corner of the page.
