# Workflow adoption · StackAI

**Show when an AI workflow pays back the team’s time.** A sponsor can compare first-week training effort with repeat use and account for review time before inviting another team.

[Open the interactive concept](https://shalaka003.github.io/stackai-adoption-review/) · [One-page proposal](brief.pdf) · [Product reference](https://web.dev.stack-ai.com/blog/stackai-gives-you-a-team-of-ai-experts-to-deploy-your-most-complex-use-cases)

![Interactive preview of Workflow adoption](preview.png)

## Try both paths

Start in **Workflow analytics · Support triage**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Inspect setup effort | Training and review consumed an extra hour. Simplify the setup guide and repeat with the same team. |
| Preview expansion | Repeat use returned 20 hours. Test one more team and keep an eye on corrections and exceptions. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

I’d pick one repeatable document task, train a customer champion and have users reproduce the workflow on new examples without my help. Log review and training time. The repeat cohort clears a ten-hour weekly target, but easy tasks may be overrepresented.

## Pilot and rollback

**Primary measure** · Net human minutes returned per active team

Match task complexity and compare with manual work for four weeks. Measure net time per assigned task and weekly repeat users per trained user. Count failed runs. Pause on a permission error or quality decline. Return to the manual checklist and retest before adding users.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with StackAI. No production connections, transactions or live writes.
