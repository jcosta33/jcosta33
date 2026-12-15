# Hi, I’m José Costa

I’m an engineer at [Frontify](https://github.com/Frontify). I also have a habit of turning small questions into rather large side projects.

## [Sourdaw](https://github.com/jcosta33/sourdaw)

One day I caught myself wondering, **“If I can vibe code, can I vibe mix?”**

The sensible thing would’ve been to write a plugin. So naturally, I decided to build an entire digital audio workstation by myself.

That’s how Sourdaw started. It’s open source, runs in the browser and on desktop, and lets you make music with friends. You can also ask an agent to tweak the mix. If it turns out you liked the bass where it was, there’s always undo.

[![Sourdaw playing Concrete Pulse, with the kick, clap and hi-hats on the timeline and the master effects in the inspector](assets/sourdaw.png)](https://app.sourdaw.studio/)

[Open the alpha in Chromium](https://app.sourdaw.studio/) · [Explore the studio](https://www.sourdaw.studio/) · [Read the source](https://github.com/jcosta33/sourdaw)

## Working with agents

I kept giving coding agents the same instructions, which felt like a strange use of my time given who I was talking to. So I turned them into three sets of skills and a CLI.

You can use each one on its own. Here’s how I’d put them together to add a mute button to a discussion thread.

![Jam asks if mentions should still get through. Corpus records the rule. A Composition Conductor splits the button and notification work between Leads. Tracks requires an independent review of the exact commit before merge.](assets/mute-thread.svg)

[Jam](https://github.com/jcosta33/jam-skills) · [Corpus](https://github.com/jcosta33/corpus-skills) · [Composition](https://github.com/jcosta33/composition-skills) · [Tracks CLI](https://github.com/jcosta33/tracks-cli)

## Other experiments

I wanted to see how much I could get a language model to do inside a browser tab. [Client LLM](https://github.com/jcosta33/client-llm-vite) is my WebGPU playground. [Promptly](https://github.com/jcosta33/promptly) lets me select a sentence in Chrome and rewrite it locally.
