# cold-email

An agent skill for deciding whether to send a first cold B2B email, who to contact, and what to offer.

Give your agent a product description or an existing draft. If there's a good reason to reach out, you'll get a subject line and an email the buyer can evaluate without a call. If the deal doesn't make sense yet, you'll get an explanation of what to check or change.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), run the following command in your project.

```sh
npx skills add Dankosik/cold-email
```

For a global installation, add `-g`. You can also use [SKILL.md](SKILL.md) on its own. For the optional team review, keep [WORKFLOW.md](WORKFLOW.md) alongside it.

## Try it

```text
Use cold-email to decide which of these two nurseries to approach.
Draft a first email where it makes sense.

We track the return of reusable plant trays. We charge $1,200 per
nursery per season. A replacement tray costs $5. Both nurseries
care only about replacement costs.

Greenbank uses 150 trays, each once per season.
Oakfield lost 500 trays last season. Its operations manager is
looking for ways to get more of them back.

We can show a sample return log. We don't yet know how many
losses our software would prevent at either nursery.
```

Even if Greenbank lost every tray, replacing them all would cost $750. A better subject line won't change that.

At Oakfield, getting 240 more trays back would cover the subscription. The operations manager has a reason to look at the sample log and judge whether that target is plausible. A claim that the software will save $2,500 would assume it can prevent every loss.

## How it works

The reader makes two comparisons. They judge the sender against people they already know in the field. Then they weigh the offer against keeping things as they are. A fact that earns another minute of attention may still leave them with no reason to reply.

The skill helps the agent choose evidence for that particular reader, explain the economics in the email itself, and ask for a next step the evidence supports. It drafts text and leaves sending to you.

## Ask for a team review

For a high-stakes pitch, you can ask an agent that supports subagents to follow [WORKFLOW.md](WORKFLOW.md). Try it with the nursery example above or with a draft of your own.

```text
Use cold-email and its WORKFLOW.md for a team review.
Give each agent a fresh context. Tell me whether to reach out,
to whom and with what offer. If it's worth writing, give me
the subject and the complete first email. Leave sending to me.
```

One author writes the whole email. A simulated reader sees the subject and then one sentence at a time, recording where they lose interest or need an answer. A separate reviewer checks the offer and its promises against your source material. One editor decides what to change.

The reader can flag a misunderstanding before you send. Only real recipients can tell you whether they would reply.

## License

[MIT](LICENSE)
