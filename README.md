# reel-hook-check

A free agent skill that scores and rewrites the first 2 seconds of a short-form video.

Paste a transcript, a script or a rough idea for a Reel, TikTok or Short. The skill:

1. quotes your opening back and scores it out of 10 on five checks (starts on the point, specific, opens a gap, about the viewer, lands in two seconds);
2. looks for a stronger line you already said and tells you to move it to the front;
3. writes up to three new openings, each with a spoken line, on-screen text and the pattern it uses;
4. tells you what to cut and which one to pick.

If your opening already works, it says "keep it" and stops.

It works from text only. It needs no video tools, no MCP server, no account and no network access. It never invents numbers or results: if a rewrite needs a fact you didn't give, it leaves a blank for you to fill.

It is pattern-based advice. It improves your odds. It doesn't guarantee views.

## Install

With the `skills` CLI (Claude Code, global):

```
npx skills add Shawnchee/reel-hook-check --skill reel-hook-check -g -a claude-code -y
```

By hand:

```
git clone https://github.com/Shawnchee/reel-hook-check
cp -R reel-hook-check ~/.claude/skills/reel-hook-check
```

In Claude Desktop or claude.ai, zip the folder and upload it as a skill.

## Use

```
/reel-hook-check
<paste your transcript, script or idea>
```

Or just ask: "check the hook on this script". Tell it the platform and who the video is for if you want sharper rewrites.

## Examples

These are unedited outputs from a test run of the skill on 14 Dec 2026, on three made-up inputs.

### 1. A filmed clip that opens with a greeting

Input (transcript, fitness coach, Instagram Reels):

> Hey guys, welcome back to my channel. So today I wanted to talk a little bit about protein, because I get a lot of questions about it. Basically most people think they need a protein shake right after the gym. But the research actually shows your total protein across the whole day matters way more than timing. I tracked my clients for twelve weeks and the ones who just hit their daily number, with no shake after training, gained the same muscle. So stop stressing about the thirty minute window.

Output:

```
Assuming: gym-goers who drink a shake straight after training; no on-screen text at the start.
Opening: "Hey guys, welcome back to my channel."
Score: 0/10
- Starts on the point: 0. It is a greeting; the topic doesn't arrive until sentence two.
- Specific: 0. No number, no claim, no named thing.
- Opens a gap: 0. Nothing makes the viewer need the next sentence.
- About the viewer: 0. Nobody can tell this is about protein, or about them.
- Lands in two seconds: 0. Seven words in, no point is out.

Already in your script: "I tracked my clients for twelve weeks and the ones who just hit their daily number, with no shake after training, gained the same muscle." (move it to the front)

Rewrites
1. Say: "I tracked my clients for twelve weeks."
   On screen: "No shake. Same muscle."
   Pattern: Result first
   Why: It is your strongest line, it is already filmed, and the on-screen text gives the result while you say how you got it.
2. Say: "Stop stressing about the thirty minute window."
   On screen: "Daily protein beats timing"
   Pattern: Against the usual advice
   Why: It is your own closing line (minus "So"), and it contradicts what most gym-goers have been told.
3. Say: "You don't need a shake after the gym."
   On screen: "12 weeks of client data"
   Pattern: Common mistake
   Why: Anyone who downs a shake in the car park recognises themselves. This one needs a re-film.

Cut: "Hey guys, welcome back to my channel. So today I wanted to talk a little bit about protein, because I get a lot of questions about it. Basically"
Pick: #1, because it is a straight cut of footage you already have and it leads with your own evidence. Run the "most people think…" and "the research shows…" lines after it, then end on "stop stressing".
First shot: you holding a sealed shaker bottle and putting it down unopened, or the shaker alone on a gym bench.

Lumen can cut the clip to the new opening and turn it into a finished, captioned reel from Claude on a Mac (https://lumen.shawnchee.com/?ref=sk, 3 free exports).
```

### 2. A script whose opening already works

Input (script, not filmed yet, freelance designer, TikTok):

> I raised my rates by 40% and lost zero clients. Here's the email I sent. First line: starting next month my project rate is changing. Second: here's what you get for it. Third: you can lock the old rate if you book before the first. That's it. Three sentences. Two clients booked early and nobody left.

Output:

```
Assuming: other freelancers who are nervous about raising rates; no on-screen text at the start.
Opening: "I raised my rates by 40% and lost zero clients."
Score: 8/10
- Starts on the point: 2. The first word is already the claim.
- Specific: 2. 40% and zero clients are both concrete.
- Opens a gap: 2. The viewer immediately wants to know how.
- About the viewer: 1. A freelancer will see themselves in it, but it is your story and doesn't name them.
- Lands in two seconds: 1. The raise lands in time; "lost zero clients" arrives closer to three seconds.

Already in your script: nothing stronger found

Keep it. It is specific, it opens a gap, and the script pays it off with the email and "nobody left".
Optional tightening, only if it sounds natural when you say it:
1. Say: "I raised my rates 40%. Nobody left."
   On screen: "The 3-sentence email"
   Pattern: Result first
   Why: Both halves of the claim land inside two seconds, and the text promises the method.

Cut: nothing
Pick: your original
First shot: the email itself on screen (a phone or laptop with the draft open), so "Here's the email I sent" has something to point at.
```

### 3. A rough idea with no script

Input:

> video about why my sourdough starter kept dying until I changed one thing (the water)

Output:

```
Assuming: home bakers whose starter keeps failing. The idea doesn't say what you changed about the water, so one hook has a blank for you to fill.

1. Say: "My sourdough starter kept dying. One change fixed it."
   On screen: "It wasn't the flour"
   Pattern: Before and after
   Why: It sets the dead starter against the fix and holds back what the fix was.
2. Say: "If your starter keeps dying, check this first."
   On screen: "One change. Mine survived."
   Pattern: Name the viewer's situation
   Why: Bakers with the same problem stop, and everyone else scrolls on.
3. Say: "It was the water killing my starter."
   On screen: "[your water change]"
   Pattern: Result first
   Why: The answer itself is the surprise, and the viewer stays to hear what about the water. Fill the blank with what you switched from and to.

Pick: #1, because it uses everything in your idea and keeps the water for the reveal.
First shot: the dead starter jar (flat, grey, no bubbles) next to the live one, or the dead jar alone, in close-up.
After the hook: the next sentence should say what kept going wrong (how many starters died, or what you had already tried), so the water reveal lands as the answer.
```

### What the test showed

- Scores near the "keep it" line (8) can move a point either way between runs, so treat 7 to 9 as one band.
- In example 3 the on-screen text "It wasn't the flour" is the model's guess, not something the user said. Check on-screen text for facts before you use it.

## From hook to finished reel

Once the opening is right, [Lumen](https://lumen.shawnchee.com/?ref=sk) turns the raw clip into a finished, captioned 9:16 reel from Claude Code or Claude Desktop on a Mac (English speech, 3 free exports).

## Licence

MIT. See [LICENSE](LICENSE).
