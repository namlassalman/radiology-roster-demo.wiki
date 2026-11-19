# Retrospective

A short look back at how the group built the Radiology Roster with AI-DLC: the walking skeleton
first, then five feature Units built in parallel, each in its own clone, and landed on `main` by
the integration lead.

The purpose is to keep what worked and fix what didn't before the next piece of work. Each
person adds their own row in their own words, about anything: the process and the approval
gates, working in parallel clones, the AI's help, the design documents, landing and deploying,
or testing on the demo site. Keep each point short. This is about how we worked, not about who
got what wrong.

## Summary

**What Went Well.** Working as a co-located team, with AI-DLC guiding us and the agents through every phase, made collaboration and rapid prototyping work well, and the wiki kept everyone informed. Sharing decisions between people and agents beat working solo, and Change Requests were easy to make. Writing acceptance criteria and test questions before Inception gave quality a head start, leading to system tests, a UAT and an RPA run, plus a polished, branded interface. The integration lead's role in approving and landing changes, much like a capability manager's, held the parallel work together.

**Even Better If.** Getting key stakeholders together to answer the Inception questions efficiently is the biggest real-world challenge, and is usually the integration lead or ICT Capability Manager's job. The AI took many hours and tokens on Inception and roster generation; a working prototype on day 1 and more teaching, rather than just answers, would help. Quality should start earlier with richer example data, rather than being a check at the end while waiting for Units to be claimed. Most of us are used to working alone with Git and Claude Code, so we need practice coordinating as a team with the agents at the same time.

## Team rows

| Name | What Went Well | Even Better If |
|---|---|---|
| Wafi (Delivery and architecture, integration lead) | 1. Team communication is still important with or without AI. | 1. Need to learn more about AI in the context of team coordination.<br>2. AI could have been better at teaching us and not just "giving us the answers". |
| Salman (Product) | 1. Co-location of team was immensely helpful for rapid prototyping.<br>2. The structure of the project was good and the wiki really helped with communication.<br>3. Wei Min really went above and beyond to polish the tool, and has a strong "Capability Manager" ability. Wafi proved his mettle by taking the heavy load as the integration lead! | 1. Claude didn't burn so many tokens on basic tasks.<br>2. We were able to spin up a prototype earlier on day 1; just the Inception and roster generation took many hours of Claude doing "something" in the background. |
| Wei Min (Quality) |1. Writing the test questions and acceptance criteria before Inception gave me a head start.<br>2. I knew what to ask and what to test. Since i was working from quality engineering perspective, augmented the test cases and ensured quality work across the whole app: system tests, a UAT, and an RPA run to ensure systems and interface level quality.<br>3. Improved on the UI to give users a better interface to work with and to better reflect the Synapxe branding🤘🏻|1. The plan treated quality mostly as a check at the end, and for the first stretch I was waiting for units to be claimed. Resolution: Shift-left test planning,wrote acceptance criteria and pass/fail checks upfront during the Inception phase instead of waiting for developers to finish building code.<br>2. The example data was too thin to test anything real. Resolution: Replaced a sparse, one-week sample with a reusable, seven-week dataset covering all leave states and overlaps for both local and live environments.
| Kenneth Yeo (SecOps) | 1. Collaboration with the agent was good, better than the single-player mode, spreading the decision making around.<br>2. The integration lead is very important to approve changes, like a capability manager would. | 1. In real life, we don't always have all the stakeholders in the room to complete the Inception; this is typically the integration lead / ICT Capability Manager role.<br>2. Most of the team members using Git and Claude Code are solo contributors; this is a good exercise in using AI in a team in multiplayer mode.<br>3. We need to learn how to collaborate with our team and the agents at the same time. |
| Kelvin (Design) | 1. Impressed that we can work collaboratively using AI-DLC as a framework to guide us, with the agent's help, through all the phases.<br>2. Change Requests were easy to implement. | 1. During the Inception phase, in the real world, how do we get the key stakeholders together to answer the questions efficiently? |

Follow-ups from this retrospective go to the integration lead, who adds them to the next piece
of work or to the team's practices.
