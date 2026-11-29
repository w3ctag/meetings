# TAG Minutes - Week of 23 November 2026

This agenda can be viewed on [Github](https://github.com/w3ctag/meetings/blob/gh-pages/2026/telcons/11-23-agenda.md).

## Pacific Breakout (Asia / Australia / West America) - [2026-11-23](https://www.timeanddate.com/worldclock/converter.html?iso=20261123T220000&p1=224&p2=43&p3=136&p4=195&p5=33&p6=248&p7=240)

Present: Heather, Marcos, Brian, Mike, Jeffrey

Regrets:

Scribe: Heather

### [design-reviews#1283: [wg/rml] RML Working Group](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1283) ([Github](https://github.com/w3ctag/design-reviews/issues/1283)) - @bkardell

Brian: We should probably pass on this. The TAG doesn't seem to have a lot of relevant experience here. My main concern, which is not unique to this group, is that they are using something not in the W3C's control as a registry (W3ID). Have we ever weighed in on that kind of behavior? Do we have any applicable principles?

Jeffrey: The registry principle is related. 

Brian: Privacy and security concerns are enforced differently, too. How do we weigh in on that since it doesn't happen in a browser? 

Jeffrey: All the concerns are worth mentioning in the charter review. We are not blocking the charter and they should keep working, but these are things they should be careful about as they produce their specifications.

Brian: Will write up something for review. 

Jeffrey: Sarven will probably be helpful in offering more context. I will assign him to this review as well.


### [design-reviews#1197: Incubation: Autofill Event](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1197) ([Github](https://github.com/w3ctag/design-reviews/issues/1197)) - @marcoscaceres, @matatk, @hlflanagan, @christianliebel

Heather: Some discussion happened in Slack; recorded history mentioned waiting on Marcos and Matthew. 

Marcos: This is ready.

Heather: I'll post what we have?

Marcos: Sounds good.

### [design-reviews#1198: Incubation: CPU Performance API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1198) ([Github](https://github.com/w3ctag/design-reviews/issues/1198)) - @jyasskin, @marcoscaceres

Jeffrey: I've posted this and marked it as pending their response based on last week's discussion and Marcos' approval.

### [design-reviews#1224: Incubation: Lightweight and Conditional Tracing for long animation frame timing API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1224) ([Github](https://github.com/w3ctag/design-reviews/issues/1224)) - @jyasskin, @hlflanagan, @xiaochengh

Jeffrey: The proponents have replied with a few thoughts. They will rename "conditional" to be more descriptive of what's actually happening or intending to happen. We suggested that this mark will only be useful for a specific kind of incident; their default is that it would apply to all possible incidents and they can add a dictionary parameter to filter it later. The design principles say use a dictionary when you have a bunch of same-type paramters or other optional stuff; this function takes a string for a start and end, and an optional third parameter, so our current guidance says use a dictionary for that. Noam suggests that's a performance problem, and later said they aren't using a dictionary for other reasons. Do we agree with that? Do we want to update the design principles?

Marcos: If they start stacking on more optional things, they will get in trouble without a dictionary. 

Jeffrey: There might be a hot path, but it wasn't mentioned so we can't use it for the design principles. 

Marcos: it seems questionable. 

Jeffrey: I suggested caching the dictionary on the JS side; the binding layer might be expensive, but we'd need a measurement to have an exception in the design principles. I will draft a comment that says the overall design looks like they are investigating the right things, but we're worried about the reluctance to use a dictionary. 

### [design-reviews#1238: Incubation: WebMCP](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1238) ([Github](https://github.com/w3ctag/design-reviews/issues/1238)) - @jyasskin, @marcoscaceres, @matatk, @toreini, @christianliebel

Jeffrey: In the plenary last week, Marcos and Ehsan were eager to post the draft comment we have in the Google Doc. My concern is that the Google Doc has not been cleaned up based on the comments I left before TPAC. Would at least like people to revise to make it consistent. 

Marcos: We thought you were going to do that!

Jeffrey: I think it would be better for the original authors to work on that. There are several areas that are still not entirely clear. 

Marcos: I will have another look and see what needs to be clarified.

Jeffrey: Note that there is a more detailed explanation as to why the declaritive model is not sufficient for WebMCP; we need to respond to that argument. Our draft seems to say that they should focus on ways to enhance HTML, while they are saying we need to enhance JavaScript. 

Marcos: The position is not a declaritive vs imperitive solution; it's not an either/or. What was frustrating about the proposal was they weren't clear as to what the problem is, so why is enhancing HTML too hard? So, we may need a WebMCP-like thing, but we also haven't been shown where HTML doesn't suffice.

Jeffrey: I asked them that and posted their input in private-brainstorming. Yoav also posted something on his blog. Perhaps we say these explanations to in the Explainer, but also acknowledge them in our comment. 

Marcos: I will go through what you posted a few days go. If there is anything else, let me know. But I want to get this resolved without endlessly circling on the back-and-forth.

Jeffrey: I don't think we should send wrong comments or things that ignore the discuss them we asked them to have. 

Marcos: I have read what they posted in October and was unconvinced. It seemed insufficient. It is also not critical that what we come out with be perfect because the charter is still under discussion.

Brian: Sometimes I think the TAG can't agree on something, and we should just say that and where we are divided. So if we can't build a consensus answer, can we resolve anyway?

Jeffrey: I would be ok with "some of the TAG things this, others think that"

Marcos: I'm concerned about how many times we need to go around to get this good enough.

Jeffrey: We can say we disagree about whether this is good enough.

Heather: When you say "only Jeffrey says this isn't good enough", is that the comment or the explainer?

Marcos: The comment.

Heather: I'll spend some quality time on the comment this week. Need to anyway in order to chair the Agentic Web group.

Brian: I'd like to review the comment again. I remember being more convinced about why they want more than the declarative solution.

### [design-reviews#1251: Other Spec Review: JS Self-Profiling Markers (ProfilerSample.marker)](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1251) ([Github](https://github.com/w3ctag/design-reviews/issues/1251)) - @jugglinmike, @marcoscaceres, @bkardell

Mike: This is my court. I will post the comment with some minor additions.

Brian: The edit will be rearticulating some of the existing concerns. 

### [design-reviews#1285: Incubation: Declarative Performance Observer](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1285) ([Github](https://github.com/w3ctag/design-reviews/issues/1285)) - @bkardell, @hlflanagan

Heather: This reminded me of the Attribution spec, which didn't give warm-and-fuzzy feelings. Brian's concern was about the phrase "including during states where the application itself no longer exists" because that opens lots of "interesting" things.

Brian: There were also some comemnts that initially seemed bikesheddy, but we have loggers, and the Reporting API, and Network Error Logging. Naming implies sometthing Javascript, to be aligned with the rest. But it's not Javascript. Some should maybe be put into those other APIs. Part about existing between app lifetimes, is risky similar to Attribution.

Heather: Overall, we're both seeing interesting architectural issues. Anyone want to chime in before we draft?

Jeffrey: I think those are all important questions to ask.

Heather: I'll draft this week. After WebMCP. This will be "we have questions", not a resolution.

### [design-principles#619: Question: can we better define the intention of the "disable scripting" user preference ](https://github.com/w3ctag/design-principles/issues/619) - @marcoscaceres

Jeffrey: We asked questions in September about browser differences and what users want. Their response was that no one wants to ask what the users want, but we can't really say anything without a user study.

Marcos: Doing real user studies is enormously difficult. Not sure how to proceed. I will think about it. 

Jeffrey: I'm not sure we want the answer to this in the Design Principles. Perhaps just in a spec on what disable scripting does. (Not a strong opinion.)

Brian: Is that completely standard, what browsers do in this case? 

Jeffrey: Noam says browsers are generally aligned on this. 

Brian: Maybe it's worth asking how this works in Private Mode; seems to be related.

Jeffrey: Maybe it should go in the security and privacy questionaire. We have a private browsing question there: https://www.w3.org/TR/security-privacy-questionnaire/#private-browsing

Brian: Agree.

Jeffrey: I will post that suggestion. 

### [design-principles#616: Create an "accessible by default" principle.](https://github.com/w3ctag/design-principles/pull/616) - @jyasskin, @atanassov

Jeffrey: I've merged this based on last week's discussion and Brian's approval.

### [design-reviews#1301: Incubation: Responsive Image Fine-Tuning Knobs](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1301) ([Github](https://github.com/w3ctag/design-reviews/issues/1301)) - @marcoscaceres

Marcos: Have not had a chance to look at it. 


## Atlantic Breakout (America / Europe) - [2026-11-24](https://www.timeanddate.com/worldclock/converter.html?iso=20261124T140000&p1=224&p2=43&p3=136&p4=195&p5=33&p6=248&p7=240)

Present: Heather, Jeffrey, Ehsan, Yves, Lola, Dan, Christian, Brian, Matthew, Sarven, Hadley, Luke

Regrets:

Scribe: Heather

### [process#55: Update member guide](https://github.com/w3ctag/process/pull/55) - @lolaodelola, @hadleybeeman

Lola: We spoke about this at plenary last week. 

Jeffrey: I left comments.

Lola: I will reply to those. Any other reviews to discuss? Most of Jeffrey's comments were grammatical in nature.

### [design-principles#628: Add the improve-existing principle](https://github.com/w3ctag/design-principles/pull/628) - @csarven, @jyasskin

Jeffrey: I had spoken with Sarven about this. I am to make comments on the PR (e.g., examples).

### [design-principles#621: Add new fragment directive guidance](https://github.com/w3ctag/design-principles/pull/621) - @tabatkins, @jyasskin

Jeffrey: We think this is ready to merge. I think Marcos has looked at it, but I want someone to review.

Yves: I think I did last time. Unless there are changes since then, I approved it.

Brian: Should we wait for the various things to be upstreamed before we recommend this? We need time before we advise on best practice. I like the principle, but i think we need more experience.

Lola: Isn't this experience borne out of Tab doing something a specific way, being told that's wrong, and then doing something a different way? We have already advised on a direction. Does anyone else have strong objections? <silence> Please merge.

### [private-browsing-modes#7: Enhance documentation on lockdown modes and private-mode behavior](https://github.com/w3ctag/private-browsing-modes/pull/7) - @christianliebel, @hlflanagan, @jyasskin

Christian: I think there is disagreement. Marcos thinks we should not give people advice to make a distinction between private browsing and normal browsing. What do we want to do?

Lola: I thought Marcos was going to suggest a change? We should wait for that.

### [agentic-browsing-finding#22: Proposed update to the identity delegation section](https://github.com/w3ctag/agentic-browsing-finding/pull/22) - @hlflanagan

Heather: Came out of a discussion with Ehsan. I proposed text. Jeffrey poked some holes, and I haven't yet reviewed his comments.

Ehsan: Thank you Heather. Is it ok if I branch from your PR and add my additions. I have some discussions from identity delegation and age assurance that might be good to include. Your PR is long enough, so I'm not sure I can do that.

Heather: Don't know best practices, but I'm not precious about any of it. If you think it's sensible, do it.

Ehsan: Want the reviewing process to be less confused.

Lola: You can open a PR in a different branch, right? Can branch off Heather's branch, and open a separate PR.

Heather: That sounds a little complicated. Since we're working on a draft anyway, would it make sense to accept Jeffrey's changes, merge the thing, and then edit some more. This isn't a final document.

Ehsan: I don't have a preference. Jeffrey?

Jeffrey: I haven't re-read this today, but I think it makes sense to go ahead and merge this then do a PR on top of it. You can start your PR before we merge by creating a branch on top of Heather's. 

#### Agents in the Priority of Constituencies

Lola: At TPAC, we decided to add agents to the priorities of constituencies because that was requested? 

Jeffrey: I think we decided not to do that.

Lola: I thought we'd gotten information at TPAC that this would be useful for developers.

Ehsan: It was not a decision; it was a request to have a TaskForce to discuss and decide.

Dan: That matches my recollection as well. 

Hadley: I don't remember the discussion in which we decided not to do this, but after TPAC I think it would be useful to do it if we put them explicitly under user agent so we can solve this definitively. 

Brian: search engines aren't in the priority of constiteuncies or browsers. I don't think there is any precedent for machines being a contituency.

Lola: We should take all these things into consideration. 

Matthew: I agree with Brian, Lola, and Hadley - we need to be definitive about this. There are loads of machines we could have included in the priority of consituencies, search engines being a good example. I think they would be in the place of the entity that created the machine. If the UA made it, it sits with them. If it is the user's and acts on their behalf, it should sit with them.

Lola: We shouldn't figure this out in this meeting. Who should be on this task force? Dan, Ehsan, Lola, Brian, Hadley, Heather, Matthew - we'll start something on Slack. 

Ehsan: I have a question. The priority of constituencies has an element of determinism and heuristic behavior. So, humans should be heuristic, not machines. 


### [agentic-browsing-finding#17: Remove sections which duplicate Lethal Trifecta](https://github.com/w3ctag/agentic-browsing-finding/pull/17) - @christianliebel, @toreini

Christian: Pending the general overhaul of that finding.

Ehsan: I have a PR going through review addressing the term.

### [agentic-browsing-finding#18: Cite Identity Delegation](https://github.com/w3ctag/agentic-browsing-finding/pull/18) - @christianliebel, @hlflanagan

Christian: Pending the general overhaul of that finding.

### [tag.w3.org#107: Expect 8 hours per week instead of 1 business day.](https://github.com/w3ctag/tag.w3.org/pull/107) - @jyasskin, @hlflanagan

Jeffrey: Based on feedback from people in China who are expected to work longer than 8 hours a day. We want to be clear we are not expecting that. 

Lola: I agree we should be more explicit.

Matthew: Will this fix the WBS form that asks for nominations? Because that says 4 hours.

Jeffrey: That's a separate problem. This doc will give us leverage to fix that.

Lola: Jeffrey, please merge. 

### [privacy-principles#469: Suggested new sub-section to 1.2 (Vulnerability), titled "1.2.2 Vulnerability Impact"](https://github.com/w3ctag/privacy-principles/pull/469) - @toreini, @hadleybeeman

Hadley: Writing a comment on that.

### [design-reviews#1273: WG New Spec: VCALM v1.0](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1273) ([Github](https://github.com/w3ctag/design-reviews/issues/1273)) - @jyasskin, @hadleybeeman, @hlflanagan

Heather: We're waiting on Hadley to verify the comment.

Hadley: I'll look. 

Jeffrey: Think Heather should be free to post once Hadley says it's ok.

Lola: Go ahead.

Hadley: Looks great.

### [design-reviews#1152: Incubation: Scoped Focusgroup](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1152) ([Github](https://github.com/w3ctag/design-reviews/issues/1152)) - @matatk, @lukewarlow

Matthew: It's closed.

### [design-reviews#1198: Incubation: CPU Performance API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1198) ([Github](https://github.com/w3ctag/design-reviews/issues/1198)) - @jyasskin, @marcoscaceres

Jeffrey: Closed. 

### [design-reviews#1202: Question: Could the TAG help define "The Web Platform" vs "The Web" or some other useful distinctions?](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1202) ([Github](https://github.com/w3ctag/design-reviews/issues/1202)) - @jyasskin, @ylafon, @bkardell, @hadleybeeman

Brian: We did take an action related to the thing that prompted this. We haven't started a document on this, and as much as I would like to, I don't think we have the bandwidth to take this on. 

Lola: So we should close this.

Heather: We talked about this at the F2F; it seems like an interesting but intractable problem. 

### [design-reviews#1184: Incubation: IdP-Initiated FedCM](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1184) ([Github](https://github.com/w3ctag/design-reviews/issues/1184)) - @hadleybeeman, @toreini

Ehsan: I was waiting for Hadley to share her opinion on my comments. 

Hadley: I've reviewed it. It's over to you again.

### [design-reviews#1161: WG New Spec: RDF 1.2 N-Triples](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1161) ([Github](https://github.com/w3ctag/design-reviews/issues/1161)) - @csarven, @ylafon

Sarven: We had an agreement to close and prepare text. We're mostly aligned on the text now. Yves and Jeffrey should have a look. 

### [design-reviews#1181: WG New Spec: Web Sustainability Guidelines](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1181) ([Github](https://github.com/w3ctag/design-reviews/issues/1181)) - @jyasskin, @csarven

Jeffrey: This is a challenge. I drafted a review into a Google doc; the Guidelines need a lot of work. I don't want to fix all the issues directly nor block the document. If we let it go ahead, it still needs to go through AC review. So, we can leave our concerns but let it go forward.

Yves: Maybe decline the review?

Jeffrey: I'm suggesting "Concerned: Proceed with Caution"

Lola: I think that fits well with something like this. I've been concerned about this work because I do not know who is qualified to perform reviews against it. More work needs to be done with finding people who can review against this. 

Matthew: The last time we reviewed this, we found things that conflicted with each other. I think the high level principles are good ones to aim for, but with respect to actually testing stuff, objective measures that we can reliably do would be helpful. One of the challenges they have is that there was pushback against a more normative success-criteria style. 

Jeffrey: My feedback doesn't talk about that. I think we need a first sentence that says "here's what we want you to do going forward: you need to test this by reviewing several projects against it and showing that it can be used in practice, and we think you should recharter as a working group and take it to REC."

Matthew: I think they've tried that.

Jeffrey: I think having the TAG say they should be a WG might help with the original objection to them being a WG.

Sarven: The group made effort to test some of what's in the doc. Not everything may be testable, but if there is something there, that's probably sufficient. It might not look like testing a traditional protocol. 

Jeffrey: They had an attempt to document what was objectively testable and what was not, and most of it was wrong. So rather than fix it, they took it out. Eventually, there may be an ecosystem of people that test against this (similar to a11y) but it's not that mature yet. 

Lola: On the a11y guidelines, there are similarities, but the fact that WCAG exists as a set of conformances makes things easier. There needs to be a headliner comment that this needs to happen. I have no preference if this should be a WG or IG. I am worried about the practicality of implementing the doc.

Hadley: I am not convinced that where this fits in the W3C process is our thing. Can we still help by focusing on what is architectural? Let's get this to where it can make a difference is, but we should focus on where our authority is.

Jeffrey: I can omit that they recharter in a particular way; we can respond to that as individuals. I will revise the proposed text and send to Slack. Would people be ok with me sharing the draft with Tzviya so she knows what's coming?

Lola: I don't think there's any harm with posting the comment. I don't think you need to wait for us.

Jeffrey: I want this to be a closing comment. 

Lola: Last week, we said someone is supposed to update them that we are reviewing this.

Jeffrey: Yes, I did that, and gave us two weeks.

Lola: Who needs to review this? I don't think we need to bring it back to a call.

Hadley: +1 to Lola. If you think that communicating with Tzviya correctly would help, I wouldn't stop you.

### [design-reviews#1237: Other Spec Review: CSS Image Animation](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1237) ([Github](https://github.com/w3ctag/design-reviews/issues/1237)) - @bkardell, @matatk

Matthew: Nothing new since last we discussed this. Made comments in private-brainstorming. 

Brian: I have not had a look. Will do so.

### [design-reviews#1218: Media Capture Capability Elements  (part of PEPC)](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1218) ([Github](https://github.com/w3ctag/design-reviews/issues/1218)) - @jugglinmike, @toreini

Ehsan: The proponents got back to us. They partially addressed it. I have a few remaining questions and have drafted a comment to discuss with Mike. Heather, if you want to take a look, please do so.

### [design-reviews#1219: Incubation: Platform-provided behaviors for custom elements](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1219) ([Github](https://github.com/w3ctag/design-reviews/issues/1219)) - @bkardell, @lukewarlow

Luke: I think counts as withdrawn?

Dan: If you're looking to turn this around, I know there were some suggestions we might share that might be helpful for the proponents. 

Brian: Let's hit the snooze button for six months. 

Jeffrey: We mark it as pending; it will come back to us if they don't reply in six months. 

Lola: How did this come to us if it doesn't have buy in?

Brian: It is related to a lot of other problems people are working on.

Jeffrey: and it is in Incubation.

### [design-reviews#1229: WG New Spec: Attribution](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1229) ([Github](https://github.com/w3ctag/design-reviews/issues/1229)) - @bkardell, @toreini, @hlflanagan

Heather: Ehsan got to attend the WG meeting. They were going to address a bunch of things. Ehsan was going to do something...?

Ehsan: Haven't finalized my review. They were discussing having a PR but didn't have it yet. For the explainer part

Heather: Would it be useful for us to say "we understand you're developing a PR, but here's our input that might be covered by your PR" to get it out of our queue?

Ehsan: Lola had some discussion points on the Slack. Are you concerns included in the previous draft?

Lola: My questions are about trying to understand. Don't let them block you.

Ehsan: I'll look at their latest PR and see if they've addressed it and be in touch.

Heather: If they don't have a PR yet, post what you have with an acknowledgement.

### [design-reviews#1239: Other Spec Review: CRA web browser standard](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1239) ([Github](https://github.com/w3ctag/design-reviews/issues/1239)) - @toreini, @hlflanagan

Heather: We can't submit the comment, so we'd like to close.

Lola: OK to close.

Ehsan: Simone is also happy to send whatever we have to his contacts in the EC.

### [design-reviews#1246: WG New Spec: Additional Windowing Controls](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1246) ([Github](https://github.com/w3ctag/design-reviews/issues/1246)) - @jugglinmike, @bkardell

Brian: I haven't looked at this recently. We had a proposed comment. Can we give it 24 hours then post if no one has other thoughts?

Lola: Post the link in Slack and let people know. 

### [design-reviews#1254: Incubation: Cross-Origin Storage](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1254) ([Github](https://github.com/w3ctag/design-reviews/issues/1254)) - @ylafon, @bkardell, @dandclark

Dan: I have started drafting something in a Google doc; link is in private brainstorming. Concerns raised include whether AI model sharing can fit into the proposal. Brian, you talked about cross-vendor viability might not be there. Maybe you could mention those concerns?

Christian: I am a co-editor of this proposal. I can offer that the proponant joins the next plenary to explain further.

Dan: I would find that helpful. I don't think it's fair to post this as a closing comment.

Christian: We have spoken with the other vendors; there is interest to solve this somehow. 

Lola: Christian, Dan, Brian, Yves, please organize a time for Tom to talk to you. It can be in an Atlantic call; it doesn't have to be part of our regular breakouts. Just let us know the time. 

### [design-reviews#1264: Incubation: Filterable select](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1264) ([Github](https://github.com/w3ctag/design-reviews/issues/1264)) - @matatk, @dandclark

Matthew: we are waiting to see alt proposal.

Dan: Joey is requesting approval to ship a parser change that would make the simpler proposal possible: https://groups.google.com/a/chromium.org/g/blink-dev/c/3IKuJLCd55Y/m/32B9dxTiCwAJ We should know in ~ a week whether this'll be approved to ship.

### [design-reviews#1291: Incubation: WebAuthn Conditional UI without Autofill](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1291) ([Github](https://github.com/w3ctag/design-reviews/issues/1291)) - @toreini, @hlflanagan



### [design-reviews#1293: Other Spec Review: WebAuthn Cross-Device Fallback URL Extension](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1293) ([Github](https://github.com/w3ctag/design-reviews/issues/1293)) - @toreini, @hlflanagan



### [design-reviews#1296: Incubation: The `<agecheck>` element](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1296) ([Github](https://github.com/w3ctag/design-reviews/issues/1296)) - @toreini, @christianliebel



### [design-reviews#1308: Other Spec Review: Prompt API Sampling Mode](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1308) ([Github](https://github.com/w3ctag/design-reviews/issues/1308)) - @jyasskin, @toreini



### [design-reviews#1286: [wg/dp] Digital Policy Group Charter](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1286) ([Github](https://github.com/w3ctag/design-reviews/issues/1286)) - @csarven



### [user-agents#20: Meta: Make progress on this document.](https://github.com/w3ctag/user-agents/issues/20) - @jyasskin, @csarven, @bkardell



### [explainer-explainer#31: Meta: Make progress on this document](https://github.com/w3ctag/explainer-explainer/issues/31) - @jyasskin, @matatk



### [design-reviews#1312: Rename "Other Spec Review" to "Browser Implementation Review"](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1312) ([Github](https://github.com/w3ctag/design-reviews/pull/1312)) - @jyasskin



### [design-reviews#1268: Other Spec Review: Registries developed by the Media WG](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1268) ([Github](https://github.com/w3ctag/design-reviews/issues/1268)) - @hlflanagan



### [design-reviews#1217: Question: How to reduce apex domain modifications for IDPs using FedCM](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1217) ([Github](https://github.com/w3ctag/design-reviews/issues/1217)) - @ylafon



### [design-reviews#1243: Service discovery](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1243) ([Github](https://github.com/w3ctag/design-reviews/issues/1243)) - @matatk

Matthew to review Heather's comment.

### [process#50: Re-wording TAG review outcomes](https://github.com/w3ctag/process/issues/50)




## Eurasia Breakout (Europe / Asia / Australia) - [2026-11-25](https://www.timeanddate.com/worldclock/converter.html?iso=20261125T090000&p1=224&p2=43&p3=136&p4=195&p5=33&p6=248&p7=240)

Present: Hadley, Marcos, Christian, Luke, Sarven, Ehsan, Lola, Yves, Matthew

Regrets: 

Scribe: Christian

### [private-browsing-modes#7: Enhance documentation on lockdown modes and private-mode behavior](https://github.com/w3ctag/private-browsing-modes/pull/7) - @christianliebel, @hlflanagan, @jyasskin

Christian: we are stuck here. there is disagreement on how to proceed here. 

Marcos: I think it's easy to fix, I haven't had time.

Luke: tl;dr?

Christian: this is an older finding from the TAG. this PR meant to update it. but because there are lockdown modes now, and to clarify how they fit into that picture, that was the PR

Marcos: and the other part too

Christian: right. how APIs shoudl be detectable or how they should behave. and this leads to detectability of private browsing mode. Marcus thinks that should not be the case.

Marcos: all APIs should assume you're in private borwsing mode. and you should not be able to detect that you are not in private browsing mode

Hadley: +1 to that.

Marcos: we had this thing where people log into websites liek facebook in private browsing mode, and they assume facebook doesn't know they logged in. And we talked aobut Google getting sued, and paid a heavy fine, re confusing users about what private browsing meant and whether tracking was still possible etc.

Luke: Browsers also have... incognito private browsing, lockdown mode, and then in some of them "privacy mode" rather than "private mode". Safari then has their antifingerprinting settings you can enable, and Firefox has a privacy mode.

I think you shouldn't be able to detect when someone is in private browsing mode. but is it too prescriptvie to say "you must never be able to detect when in private browsing mode." because that restricts antifingerprinting. 

Hadley: We’ve looked at this from the TAG several times. One of the reasons was that there was no standardization around any of this. Feature, threat models, etc. were different between browsers. Nobody had the appetite except us. On whether or not it’s detectable: would land in a useful conversation. Think it should not be detectable. Re fingerprinting vs privacy vs private illustrates how muddy this territority is. Think we should have the conversation because the stakes are high for users.

Marcos: Remember the case where this came up in Digital Credentials, where somebody suggested that the browser should tell the wallet that you’re in private browsing mode, so the wallet can give you an ephemeral credential. That makes sense, but you should always keep rotating them, i.e. always treat the user as if they were in private browsing mode. Otherwise, you might be trackable. European wallets do exactly that.

Hadley: You said that was controversial?

Marcos: Not settled yet, the idea was a good idea and a good intention, but I think the browser shouldn’t tell the wallet that. The wallet should just assume. Argument was that the tokens are limited. But it’s digital credentials.

Luke: What does "not being detectable" mean? Not telling them that the user is in private browsing mode? Think you can have private browsing mode different than normal browsing mode. Chrome used to throw in private browsing mode, which makes it easily detectable. On the other hand, Chromium makes the battery percentage available to websites. There is a combination of values ??? Think it would be worth that we’re clear about what we mean. Fake values maybe, but that still make sense (e.g., lie about battery percentage but not report 101%).

Marcos: Guidance should be: Don’t make it detectable, maybe lie.

Ehsan: Like the direction of the conversation, but want to be clear on what this is about. E.g., residual when private browsing finishes. Couple years ago, we did a forensic research, and there was a lot of residual left when private browsing ended. What do we try to protect? Might be tricky beyond that.

Hadley: What are we going to do? We might update the finding, and need somebody to take care of this effort, or whether we should just write a new finding.

Christian: I would update the PR to fix the issues in the existing finding and leave it there. I like the idea of writing a new finding, but looking at our capacity and our backlog, I would suggest keeping this as simple as possible.

Marcos: I think we should at least record the issues. these are valid things. based on what Ehsan said, we should go and look at what browser engines are doing, and go and find stuff in engins where they should have ejected stuff, advise them "you should have normative statements here." and then private browsing mode becomes a real thing.

Hadley: a spec by stealth?

Marcos: similar to the User Agent finding.

Hadley: First step is to record the issues, can we get a volunteer to do that?

Marcos: I can do that.

Hadley: Meta-issue, deadlines, etc.?

Marcos: Will have a look.

Ehsan: Do you need a hand?

Marcos: Yes, sounds good!

(Christian to edit the PR following the conversation, and Marcos/Ehsan to write up the issues.)

### [societal-impact-questionnaire#59: Add nonhuman animals to the natural environment question](https://github.com/w3ctag/societal-impact-questionnaire/pull/59) - @csarven, @lolaodelola

Lola: Need to review this.

### [design-reviews#1256: [wg/immersive-web] Immersive Web WG 2026 Group Charter](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1256) ([Github](https://github.com/w3ctag/design-reviews/issues/1256)) - @marcoscaceres, @matatk

Marcos: Think we’re good to go. Just a little back and forth about PCM, but fixed that.

Matthew: Agree.

Hadley: Anything else you need from the group?

Marcos: No. We’ll post LGTM.

### [design-reviews#1037: CSS Overflow Navigation Controls (Carousels)](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1037) ([Github](https://github.com/w3ctag/design-reviews/issues/1037)) - @matatk, @lolaodelola, @xiaochengh

Lola: We agreed to close it.

Matthew: We’re reviewing the draft comment.

Hadley: By whom?

Matthew: We can decide now who needs to do that.

Lola: Can look at this after this meeting.

Hadley: Review and post it?

Lola: Either, just want to close this as quickly as possible.

Matthew: Comment was written before TPAC, but echoes what was discussed at TPAC from accessibility perspective. Adding things to CSS which changes the role of things. Several aspects were considered. `inert` in the HTML sense conflicts with CSS. Now they have carousels. Some things are good, others are not so good in our opinion. Second to last bullet point in the comment (our suggestion) is to go to Open UI again, with the baseline we think is okay to include. Maybe there’s a different Open UI-based solution. List of examples is missing. Are we happy with scroll markers, scroll buttons, etc.? Is there a list? Or do we want them to rip the whole thing out? Last on was about `inert`.

Lola: I don’t see what the value is in saying we don’t support your proposal, but we support the things that enable your proposal. Would the list enable people to end up making carousels in CSS, even without CSS carousels? If we say all of these things are fine and get shipped, can the average developer go on and create carousels ins CSS which we don’t want? Think we should send them to Open UI. If they want to fix a difficult problem, they should spend time on it. Several a11y experts said carousels are not a good, accessible UI. The recommendation could also be: Do something else. Disinterested in proposing (guidance for) a solution for them. We could expect much more UX research, I wouldn’t invest more from our side.

Luke: It’s been a while since I look at this. Only one that I came across a scroll target group on anchor element, which seems ok, given HTML is used, and there is some kind of linking. That’s what CSS is for. Not sure if it changes semantics. Kind of agree with Lola here, they’ve had enough feedback. We’re not happy with the general proposal. Agree that carousels are bad, but on the other hand, developers tend do build things like this. Had some discussions at TPAC. Don’t think TAG saying "go to Open UI" is important here, we should just post our statement. Not sure all browsers will ship this. Thank them for the iteration, but keep it there.

Hadley: Sounds good, we should thank them for working with us.

Matthew: Think the draft comment captures that. Also talked to them at TPAC. If we want to close it, we can do it right now.

Hadley: Would be good if we could close it today. Has been open for ages.

---

Luke: Looked at the comment, left some comments.

Matthew: Spent years debugging carousels. Developers like to build them, and if they could be better, it would be good.

Hadley: Maybe we should say that then? Ok to post then?

Matthew: Yes, Luke just needs to thumbs-up it.

### [design-reviews#1120: CSS find-in-page highlight pseudos](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1120) ([Github](https://github.com/w3ctag/design-reviews/issues/1120)) - @matatk, @xiaochengh

Matthew: Wanted to sum up the discussion that we had, and want to come up with a draft comment. If I don’t, we can just close it. We had good engagement with the group.

Hadley: I think it’s valuable to write up what our opinion is to have it on record.

### [design-reviews#1204: Incubation: [HTML] html-in-canvas](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1204) ([Github](https://github.com/w3ctag/design-reviews/issues/1204)) - @matatk, @xiaochengh, @lukewarlow

Matthew: We talked about that at TPAC, discussion ongoing. Still seems somewhat malleable, although it’s shipped in Chrome now. One issue related to ARIA seemed important, but the minutes broke. Maybe we can make that an APA topic, and remove it from our plate.

Hadley: What are we going to do?

Matthew: Could say happy with the overall direction. Think we have a draft comment. Could help with other topics like the text metrics stuff. A small extension to HTML in Canvas could fix that. But we’re not here to do that work. The people driving the proposals are somewhat related. Not sure what more we can do.

Hadley: We could invite them both. We done that before, at one point when TTML and CSS were duplicating each other’s features. We had a meeting and invited both, and they sorted it out between themselves. If we can play a role as a catalyst, it could be an architectural contribution.

Matthew: Ok,  that sounds interesting. I will coordinate that, and come back to the group.

Hadley: Can we close the review regardless of that? Maybe you can open a separate review that highlights the connection between the two things, so we can track the discussion.

Matthew: Just checked, we sent the comment, but didn’t make it a closing comment. They did not reply to the text-metrics part. Think a closing comment would be: good that you’ve identified these concerns, work on them. Funny that this was an early review but is shipped now. Literally incubation review (WICG). We could always say, come back to us with the final version.

Hadley: SGTM, especially not repeating the previous discussion.

Matthew: Personally, I don’t feel we should close this as satisfied given it has open a11y issues. But "proceed with caution" sounds good.

(Matthew to propose a closing comment along these lines.)

### [design-reviews#1283: [wg/rml] RML Working Group](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1283) ([Github](https://github.com/w3ctag/design-reviews/issues/1283)) - @bkardell

Sarven: Message from PLH. Incorporated Brian’s comments about the relevance of the principles (ethical, privacy and web platform principles.). Think only one of them is applicable. Web platform design principles seems odd here. Charter does not have deliverables that are touching on that.

… We responded to RDF recently that error handling isn’t properly covered. Here we have a similar situation where RML will incorporate RDF and mappings. You may want to pay attention on that part. If they come back, we might have that issue again, so I would like to point it out here.

Hadley: Had a quick look, suggest giving them an outcome after the opener, e.g. "TAG sees no architectural concerns here".

Sarven: At the top? Ok, will do. Other comments?

Hadley: PLH’s deadline?

Sarven: "It’s being finalized"

Hadley: Ok, would be good if it can go out today. You have our permission to send it out.

### [design-reviews#1235: WG New Spec: Soft Navigations and Interaction Contentful Paint](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1235) ([Github](https://github.com/w3ctag/design-reviews/issues/1235)) - @christianliebel, @xiaochengh, @lukewarlow

Christian: we have a closing comment ready. it's a niche feature, adds a new performance marker. 

Hadley: any outstanding reviewers? This sounds non-architectural

Christian: it is.

Hadley: post it. 

### [design-reviews#1208: Other Spec Review: [css-text] `text-fit` property](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1208) ([Github](https://github.com/w3ctag/design-reviews/issues/1208)) - @matatk, @xiaochengh



### [design-reviews#1238: Incubation: WebMCP](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1238) ([Github](https://github.com/w3ctag/design-reviews/issues/1238)) - @jyasskin, @marcoscaceres, @matatk, @toreini, @christianliebel



### [design-reviews#1263: WG New Spec: Verifiable Credential Barcodes v1.0](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1263) ([Github](https://github.com/w3ctag/design-reviews/issues/1263)) - @hadleybeeman, @toreini



### [design-reviews#1284: Incubation: Web Haptics API](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1284) ([Github](https://github.com/w3ctag/design-reviews/issues/1284)) - @marcoscaceres, @toreini, @christianliebel



### [design-reviews#1295: Other Spec Review: Service Worker Capability Delegation for Pop-ups](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1295) ([Github](https://github.com/w3ctag/design-reviews/issues/1295)) - @ylafon, @marcoscaceres, @christianliebel



### [design-reviews#1297: WG New Spec: Verifiable Credentials Rendering Methods v1.0](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1297) ([Github](https://github.com/w3ctag/design-reviews/issues/1297)) - @marcoscaceres, @toreini



### [design-reviews#1300: [wg/agenticweb] Agentic Web Group Charter](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1300) ([Github](https://github.com/w3ctag/design-reviews/issues/1300)) - @marcoscaceres, @toreini



### [design-reviews#1212: WG Revision: WebTransport](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1212) ([Github](https://github.com/w3ctag/design-reviews/issues/1212)) - @toreini



### [design-reviews#1304: Incubation: Custom Highlight API Extensions](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1304) ([Github](https://github.com/w3ctag/design-reviews/issues/1304)) - @toreini



### [design-reviews#1282: Other Spec Review: OfflineAudioContext Incremental Rendering](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1282) ([Github](https://github.com/w3ctag/design-reviews/issues/1282)) - @christianliebel



### [design-reviews#1305: WG New Spec: SHACL 1.2 Profiling](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1305) ([Github](https://github.com/w3ctag/design-reviews/issues/1305)) - @csarven



### [design-reviews#1306: WG New Spec: SPARQL RL](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1306) ([Github](https://github.com/w3ctag/design-reviews/issues/1306)) - @csarven



### [design-reviews#1307: WG New Spec: SHACL 1.2 User Interfaces](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1307) ([Github](https://github.com/w3ctag/design-reviews/issues/1307)) - @csarven



### [design-reviews#1294: WG New Spec: SHACL 1.2 Inference Rules](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1294) ([Github](https://github.com/w3ctag/design-reviews/issues/1294)) - @csarven



### [design-reviews#1266: Other Spec Review: Scroll snap for single-axis scroll container](https://tag-github-bot.w3.org/gh/w3ctag/design-reviews/1266) ([Github](https://github.com/w3ctag/design-reviews/issues/1266)) - @lukewarlow




## Other

### Breakout Rollup



### [Issue Triage](https://github.com/w3ctag/design-reviews/issues?q=is%3Aissue+is%3Aopen+%28label%3A%22Progress%3A+untriaged%22+OR+no%3Aassignee%29)
