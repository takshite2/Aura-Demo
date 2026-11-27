# Aura Escalation Desk

A clickable concept mockup of a desk where human testers handle escalations from **Aura**, an AI agent that runs automations.

When Aura gets stuck or makes a mistake, it opens an escalation ticket. A tester then resolves the ticket in one of three ways: guide Aura in plain words, approve Aura's plan, or ask the dev team. The desk shows the most urgent tickets first, along with how much time is left to resolve each one. It also has a separate view for team leads.

> This is a concept mockup. All tickets, people and numbers are invented sample data. "Model A", "Model B" and "Model C" stand in for the three AI models.

## Watch the demo

[![Aura Desk demo video](demo/thumbnail.jpg)](demo/aura-desk-demo.mp4)

[Watch the demo video](demo/aura-desk-demo.mp4) (1 min 36 s, voiceover and captions). The video walks through a ticket from start to finish, shows the closed tickets and the team lead view, and covers the auto-actions and insights.

## Try it yourself

The whole mockup is one file, [`index.html`](index.html). Download it and open it in any web browser. Nothing needs to be installed. It needs internet only for its fonts.

Things to try:

- Press **Next ticket** to open the most urgent ticket.
- Open **Run replay** to step through what Aura did before it asked for help.
- Type a note to **guide Aura**, then **approve the plan** and save it as a rule.
- Switch between the **Open** and **Closed** tabs in the inbox.
- Use the view switch at the top right to change from **Tester view** to **Team lead view**.
- On **Auto-actions**, press **Simulate a new ticket** to watch the routine steps run on their own.

## Screenshots

| Tester view: inbox | A ticket and Aura's plan |
|---|---|
| ![Tester inbox](screenshots/1-tester-inbox.png) | ![Ticket and plan](screenshots/2-ticket-and-plan.png) |

| Closed tickets | Team lead dashboard |
|---|---|
| ![Closed tickets](screenshots/3-closed-tickets.png) | ![Team lead dashboard](screenshots/4-team-lead-dashboard.png) |

| Auto-actions | Insights |
|---|---|
| ![Auto-actions](screenshots/5-auto-actions.png) | ![Insights](screenshots/6-insights.png) |

## What's in it

**Tester view (the default)**
- One inbox for every escalation, sorted by urgency, with a countdown for each ticket.
- Every ticket shows a unique ID, its AI model, status, urgency and the reasons for it, time left, who it's assigned to, and who touched it last.
- A filter for each AI model, or All.
- Run replay shows what Aura saw and did, up to the moment it stopped.
- Three ways to respond: Guide it, Approve plan, Ask dev team.
- Approving a plan can save it as a rule, so Aura handles the same case the same way next time.
- Open and Closed tabs. Anyone can reopen a closed ticket.

**Team lead view**
- A dashboard of open and unassigned tickets across all three AI models, with assignment in one step.
- Auto-actions: When / If / Then steps that set urgency, send tickets to the right tester and warn before a ticket goes overdue.
- Insights: what comes in, why Aura gets stuck, and how fast tickets are closed.

Rules teach Aura. Auto-actions run the desk.

## Files

| Path | What it is |
|---|---|
| `index.html` | The mockup. Open it in a browser. |
| `demo/aura-desk-demo.mp4` | Demo video, 1080p, with voiceover and captions |
| `demo/thumbnail.jpg` | Thumbnail for the video |
| `screenshots/` | Screenshots of the main screens |
