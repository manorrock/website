# Spec Kit at Year's End: Thank You

Before we close the laptops for Christmas, I want to say thank you to everyone who helped make [Spec Kit](https://github.com/github/spec-kit) better this year.

When I [looked back in November](../../11/12/spec_kit_150k_stars.html), I wrote about what had changed in the kit since its first birthday. That was a story I could tell from the releases: what shipped, what moved out of core, and what got easier to put together. This one is harder to reconstruct from a changelog. It is about the people who made those changes happen, including the ones whose names you would never find by looking at who merged the pull request.

## The work that made core better

Somebody filed a bug with enough detail for us to see it too. Somebody reviewed a fix and asked what would happen in a repository that had already been using the kit for six months. Somebody rewrote a paragraph in the docs because the first version made sense only if you already knew the answer. That is what making the core better looks like most days, and I am grateful to everyone who did that work.

One of the changes I mentioned in November was preserving feature numbering when a project is reinitialized. If you are trying the kit in a fresh repository, there is no numbering to preserve. If your team has been using it for months, those numbers are part of how you find your work. The same goes for keeping someone's own hook configuration when they change what is installed. These fixes don't make for a dramatic demo. They matter when somebody updates the kit on an ordinary Tuesday and expects to get back to what they were doing.

Then there is the work of deciding what belongs in core at all. At the [first birthday](../../08/21/spec_kit_turns_one.html), I wrote about wanting the different pieces to feel like one kit. That doesn't mean putting every useful thing in the default install. In November, `taskstoissues` moved out of core and stayed available in the opt-in GitHub extension. People who wanted it still had a place to find it, and people who didn't use GitHub for their issues didn't have to carry it in their default workflow. I am grateful to the people who did the work on both sides of that move. Removing something from one place is the easy part of the sentence.

## The work the community made its own

The kit got better outside core, too. People wrote extensions, shared presets, built integrations and workflows, and packaged their work into bundles so another team could start somewhere better than a blank file. Other people answered questions, wrote up what worked for them, or explained where our idea of a sensible default didn't match what happened on their team. That last kind of contribution is especially useful when you spend a lot of time looking at the kit from inside the kit.

Take [Spec Kit for Azure DevOps](https://github.com/praveenlavu/spec-kit-ado). The team already has stories and tasks on a board; the contribution is figuring out how the kit can work with that board, including where a person should approve a change before it is written back. Or take the [Azure Cosmos DB extension](https://devblogs.microsoft.com/cosmosdb/spec-driven-development-comes-to-azure-cosmos-db-the-first-database-extension-for-github-spec-kit/), which brings database-specific guidance into planning and implementation. The people closest to those problems knew what was missing. I am glad they could build it without waiting for us to make it everybody's default.

A preset can be a quieter contribution and still save another team real work. If your team has worked out what it needs to ask before approving a spec, sharing that in a template gives the next team something better to argue with than a blank page. They can keep the questions that apply, change the ones that don't, and pass on what they learned. Putting that work in a catalog makes it easier for someone you will never meet to find it.

Thank you to the people who built those things, to the people who keep maintaining them, and to the people who tried them and came back with something more useful than "it didn't work." That is how work done for one team ends up helping a second.

## Ken and I are now co-maintainers

Ken is now a co-maintainer of Spec Kit alongside me. He has been added to the repository's `CODEOWNERS` file, so that is official and visible to everyone.

If you read the post about [how Ken talked me into revisiting our stale policy](../../09/10/spec_kit_mean_time_to_stale.html), you have already seen one reason I am glad to be doing this with him. I'd picked a generous window before an issue or pull request would be marked stale because I didn't want to close someone's work just because we hadn't gotten to it. Ken pointed out what the other side of that choice looked like: a backlog full of things that sat untouched for months. I was comfortable with my original decision. He gave me a reason to measure what it was actually doing.

What I appreciated was that he challenged the decision without losing sight of why I'd made it. Maintaining a project involves making a lot of choices like that and then noticing when the conditions that made them sensible have changed. I'm glad to have someone willing to say so. Thanks, Ken. I'm looking forward to sharing the work with you.

## See you in the New Year

The Spec Kit team is out for the Christmas break and will be back after the New Year. Until we're back, please don't expect activity from us in the repository: we're taking a break from reviews, issue replies, and releases. If you have something waiting on us, the quiet is the holiday, not a verdict on your pull request.

Merry Christmas, happy New Year, and thank you for all the work you put into Spec Kit this year. I hope you get some time away from the keyboard, too.
