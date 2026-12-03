Update how Team Shorts Studio writes the X post for each Short. Right now the X rule in pipeline/posts.py produces a one line summary of the video, and that is exactly what X's ranking code does not reward. Make the changes below, test them, and show me the before and after.

Why, from X's published ranking code (github.com/xai-org/x-algorithm, home-mixer/params/param.rs, checked December 2, 2026):
- The For You feed scores a post by each viewer's predicted chance of taking an action, times a weight. Copying the post's link to send it somewhere is 20, sharing by DM 5, reply 5, quote 5, follow 4, repost 1, like 0.708. Video views, video opens and video completion are all weighted 0, so the video does not help the post rank unless the text gets people to act on it.
- Negative actions weigh far more: report minus 234, mute minus 58.8, "not interested" minus 55.7, block minus 31.2. A caption that overpromises costs more than its likes earn back.
- Posts drop out of For You after 48 hours. Accounts under 50k followers get a slot for an original post that is under 2 hours old with under 200 views, picked by its early like rate.

1. In pipeline/posts.py, replace this line in BRIEF:
   "- X: one post under 260 characters, no hashtags."
   with:
   "- X: one post that works even if nobody plays the video. Open with the most specific result, number or moment from the Short, in the speaker's own words and in first person. Write it so a viewer would send it to one particular friend or coworker who needs it, and end on something people can answer from their own work or push back on. Never summarize the video, never say "in this video", "watch" or "check this out", and no links, hashtags or @mentions. Under 280 characters counted the way X counts them."

2. Enforce the X length in code, not only in the prompt. Count it the way X does (twitter-text v3 weighting: most Latin characters count 1; emoji, CJK and U+2800 count 2; any URL counts 23). If the X text is over 280, send it back to Claude once with the count and ask for a shorter version, the same way run.py retries a plan that has phrase errors. If it is still over 280, flag it on the Short instead of letting it go out.

3. In styles/skill-leap.json, add a "house_rules" field (posts.py already passes house_rules to Claude) with these rules: never use hyphens or dashes of any kind in post text; never use the word "boost"; write in natural full sentences, not fragments; only claim what the Short shows (if it says two minutes, do not turn that into hours); no emoji. Do not put these in the shared BRIEF, because other teams' brands have their own rules.

4. Keep the copy_style lessons working. If an existing "Post copy" lesson for X conflicts with the new rule (for example one that says to summarize the video), do not delete it. List it for me so I can decide.

5. Do not change the other platforms' text, the newsletter Reel flow, or anything in the edit pipeline.

Test: run posts.py on the three most recent finished Skill Leap Shorts. For each one, show me the old X text, the new X text, and the new text's X character count. Then commit the change.
