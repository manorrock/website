# Making Copilot and Spec Kit Real

This time, I am on the road internationally, working with a customer on making [Copilot](https://github.com/features/copilot) and [Spec Kit](https://github.com/github/spec-kit) real in their day-to-day work. If you know me from Spec Kit, you probably see the maintainer side of my job: issues, pull requests, and releases. The other part takes me out of the repository and into conversations with people figuring out how these tools fit into their work, in software development and beyond.

That is the part of my work at GitHub, as part of Microsoft, that I love: seeing how customers make it real for themselves. A demo starts with a problem picked to show what the tool can do. A customer starts with the codebase they have, the way their team reviews changes, and the work they need to get done this week. I learn a lot more from that second starting point.

## There is more than one way to start

For one team, a good place to start with Copilot might be understanding a part of the codebase nobody on the team has touched in a while. For another, it might be writing tests before changing that code. A team that already does both might have a different problem: getting everyone to agree on what a change should do before asking an agent to implement it.

That last problem is a good fit for spec-driven development. A spec gives the team something concrete to react to before there is a pull request to review. What should happen? What should stay the same? How will we know we got it right? Getting those answers down gives Copilot better context, but it also gives the people on the team a chance to spot where they understood the request differently. I would rather find that out in a spec than in a review of code that does exactly the wrong thing.

## The spec is one part of the kit

Spec-driven development is still part of Spec Kit, but it is not the only way to use it. As I wrote in [No Single Route, No Single Actor](../../09/28/spec_kit_agentic_sdlc.html), the work does not always arrive in the same shape. An idea might need an assessment, and the right answer might be not to build it. A bug might need a reliable way to reproduce it and a regression test, not a feature spec. The kit has opt-in workflows for assessment and bug fixes alongside the spec-driven path.

The community has shown me what this can look like in practice. The [Spec Kit for Azure DevOps](https://github.com/praveenlavu/spec-kit-ado) connects the process to the stories and tasks a team already tracks, while requiring human approval before it writes back to the board. The point is not to replace the way the team works, but to fit into it. I wrote about this example and others in [The Kit Kept Moving](../../11/12/spec_kit_150k_stars.html).

That changes the conversation I have with customers. Instead of asking whether every team should adopt the same process, we can start with where work gets stuck today. Is it figuring out whether a request is worth pursuing, agreeing on what to build, or getting a fix ready for review? The work is to understand that bottleneck, try Copilot and Spec Kit together on a real piece of work, and see what the team chooses to keep. What they keep tells me more about adoption than what worked in the demo. It also tells me, as a maintainer, where the kit helps and where it gets in the way.

It is not only about individual teams, though. Adoption runs from the top of an organization all the way down to the people writing the code, and Spec Kit can play a role at every level if you let it. An organization can use shared presets to do more than give Copilot instructions. Those presets can shape the templates teams use, change how existing commands behave, and supply new commands and scripts. Teams can combine those shared presets with their own, so a common starting point does not mean everyone has to work the same way. That is the kind of practical problem solving, for a single team or a whole organization, that I find exciting about the GitHub FDE program.

If you are a GitHub or Microsoft customer and are figuring out how to make GitHub Copilot and GitHub Spec Kit work for your organization and its teams, reach out to your GitHub or Microsoft account team and ask about the **GitHub FDE program**. Whether it is a remote call or time together in person, tell them what you are trying to do, and let's see if there is something we can do to help.
