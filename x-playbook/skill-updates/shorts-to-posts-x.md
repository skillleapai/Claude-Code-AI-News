# X

## What X's ranking code rewards (xai-org/x-algorithm, checked December 2026)

The For You feed predicts how likely each viewer is to take each action on a post, multiplies each prediction by a weight, and adds them up.

| Action | Weight |
|---|---|
| Copy the link to send it somewhere | 20 |
| Share by DM | 5 |
| Reply | 5 |
| Quote post | 5 |
| Follow the author | 4 |
| Repost | 1 |
| Like | 0.7 |
| Video views, opens and watch time | 0 |
| Not interested | minus 55.7 |
| Mute author | minus 58.8 |
| Block author | minus 31.2 |
| Report | minus 234 |

What that means for writing:

- The video counts for nothing on its own. The caption has to make someone send the post to a friend, answer it or follow him, so it has to make sense to a stranger who never heard of the tool.
- One "not interested" or mute wipes out the likes of dozens of viewers, so the caption never overpromises and never baits. The Short has to show exactly what the caption says.
- Posts leave For You after 48 hours. An account under 50,000 followers gets an extra slot for an original post under 2 hours old with under 200 views, so he answers replies in the first hour.
- Each extra post of his in the same feed scores less (100%, then 62.5%, then 44%), so 2 X posts a day at most.
- Nothing in the code penalizes length or links. Still, the main post has no link: a link goes in his own reply under the post.
- He is on X Premium, so long posts are fine. About the first 280 characters show before "Show more", so the first line carries the post.

## The caption for a Short

Write two options, each built on a different moment from the Short, and recommend the first. Saj approved this rule on December 2, 2026, and his 4 week X plan uses it.

1. **About what this Short shows, in his own words.** Take the words from the Short's script. Someone who reads the caption and then watches sees exactly that.
2. **The first line is the hook,** under 110 characters: what he did, or what a named tool did, usually his own opening line from the Short. Never a general statement about people, AI or "the old way" ("Most people...", "X is a myth", "the secret"), and never a question.
3. **Explain it to a stranger** in two short paragraphs after the hook: what the tool or feature is (its name, the plan or app it's in, where it works), what it did in the Short with the concrete details (the numbers, the names, the exact prompt in quotes), and the catch or the cost.
4. **Usually 200 to 600 characters,** never over 1,000. Count with code using X's weighting (below).
5. **End on the payoff or an honest catch.** A closing question only when it is specific and easy to answer from experience. Never "Would you trust...?", "Would you let...?" or "What would you...?" just to pull replies.
6. **Never:** what the press or "people" say; "heads up"; "in this video", "watch" or "check this out"; hype words ("insane", "BREAKING", "game changer"); emoji; hashtags; links; @mentions; "comment X and I'll send it"; any hyphen or dash; the word "boost". ChatGPT is one word.
7. **Only what the Short (or the full video's script) says.** Never a number that isn't there. Never present a made up demo business or its numbers as his own: call it a sample or a demo.
8. **Count it the way X does** (twitter-text v3): most Latin characters count 1; emoji, CJK and U+2800 count 2; a URL counts 23. Count after the blank lines are converted to U+2800.

### Approved examples (December 2026)

**Short: Claude ran ElevenLabs for me** (from "Claude made me a 15k commercial")

```
Claude could run ElevenLabs for you, and you don't even need an API key.

After Claude built me a 3D commercial in Blender, I typed "use ElevenLabs in my Chrome browser to make a voiceover and background music, and add them to the video."

It opened ElevenLabs right in my browser and did the whole thing on its own. You just need the Claude in Chrome extension and to be logged into ElevenLabs. I'm on the Starter plan, which is about six bucks a month.
```

**Short: Claude built me a performance monitor** (from "Claude is now an App Factory for everyone")

```
This little app in my menu bar shows how hard my computer is working, and Claude built it from one prompt.

It's a new feature in the Claude desktop app called Install as app, in beta on Mac and Windows. Now I see my CPU and memory at a glance, and one click opens live graphs plus the five apps using the most right now.

The catch is, it needs full access to run programs on your computer, and Anthropic doesn't review these apps. So only give that to apps you made yourself or really trust.
```

What the old rule wrote for that same Short, and why it was replaced: "Activity Monitor is fine, but I'd rather see it at a glance. So Claude built me a menu bar app... Would you let an AI app read your system stats?" A stranger can't tell what Install as app is or how to get it, and the closing question is the bait pattern Saj rejected.

### In the Short's posts file

Under `## X (pick one)`, give `### Option 1 (recommended)` and `### Option 2`, each with a one line label of the moment it's built on and its X character count, then the caption in its own code block.
