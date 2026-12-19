# Cubase MCP plugin

Work with an AI assistant in the project that is open in **Cubase 16**: *"Write a bass line under the chorus"*, *"Why is
the vocal hard to understand?"*, *"Take that back"*. This plugin connects your assistant to
[Cubase MCP](https://github.com/johannhartmann/cubase-mcp) and adds 25 [Agent Skills](https://agentskills.io) for
arranging, mixing, melodies and lyrics, and sound choice.

## Install

**1. Cubase MCP itself.** It runs inside Cubase, on a Mac with Apple silicon and macOS 15 or later. Follow steps 1 to 3 of
its [Quick start](https://github.com/johannhartmann/cubase-mcp#quick-start). Without it, this plugin has skills but no
tools.

**2. This plugin**, with the command for your assistant, in a terminal:

| Assistant | Command |
|---|---|
| Claude Code | `claude plugin marketplace add johannhartmann/cubase-mcp-plugin`<br>`claude plugin install cubase-mcp@cubase-mcp` |
| Codex, ChatGPT desktop app | `codex plugin marketplace add johannhartmann/cubase-mcp-plugin`<br>`codex plugin add cubase-mcp@cubase-mcp` |
| Gemini for Mac (its Antigravity button) | `/Applications/Gemini.app/Contents/Helpers/agy plugin install https://github.com/johannhartmann/cubase-mcp-plugin` |
| Antigravity | `agy plugin install https://github.com/johannhartmann/cubase-mcp-plugin` |
| Gemini CLI | `gemini extensions install https://github.com/johannhartmann/cubase-mcp-plugin` |

**3. Try it.** Restart the assistant, open a project in Cubase, start a new chat and ask: *"Which project is open in
Cubase, and what sections does it contain? Leave it unchanged."*

Claude Desktop, other clients, updating, removing, and what to do when it does not work:
**[Connect your assistant](https://github.com/johannhartmann/cubase-mcp/blob/main/docs/clients.md)**.

Good to know: the connection goes to `http://127.0.0.1:7720/mcp` on your own Mac. If you added that server by hand
before, remove that entry, or every tool appears twice. Save your project before you let an assistant change it.

## The skills

You need not call them: ask for what you want, and the assistant loads the skill that fits.

| Skill | Use it to |
|---|---|
| [cubase-adapt-reference](skills/cubase-adapt-reference/SKILL.md) | Find the production decision that makes a reference section work (a delayed bass entry, a subdivision change, an added octave, a pre-chorus gap, a widening return) and realize it with the target song's own material. |
| [cubase-arrange-by-ear](skills/cubase-arrange-by-ear/SKILL.md) | Make a section entrance (usually a chorus) land harder by changing the arrangement, not the level. |
| [cubase-counterline](skills/cubase-counterline/SKILL.md) | Write an instrumental countermelody, answer phrase or obbligato line around an existing lead in Cubase, so that it moves when the lead holds or rests and never competes with it, and check that by ear. |
| [cubase-hook-clarity](skills/cubase-hook-clarity/SKILL.md) | Find out whether a weak hook is caused by the tune or by the accompaniment, by comparing its repetitions and auditioning tightly scoped variations. |
| [cubase-listening](skills/cubase-listening/SKILL.md) | Listen to a Cubase passage or an approved reference through Cubase MCP and say what is heard with evidence. |
| [cubase-loop-to-song](skills/cubase-loop-to-song/SKILL.md) | Grow a looping 4- or 8-bar idea into a song form (intro, verse, pre-chorus, chorus, bridge, outro) with contrast and an energy curve, laid out on Cubase's arranger track and checked by ear at every section change. |
| [cubase-lyrics-to-melody](skills/cubase-lyrics-to-melody/SKILL.md) | Write or revise song lyrics in a character's voice and fit them to a melody that exists in Cubase, syllable by syllable, with stresses, vowels, breaths and phrase rhymes checked against the notes. |
| [cubase-mix-by-ear](skills/cubase-mix-by-ear/SKILL.md) | Diagnose a mix problem (a masked word, a lost entrance, a muddy passage) by listening to controlled alternatives in Cubase, then try the smallest useful change. |
| [cubase-motif-development](skills/cubase-motif-development/SKILL.md) | Develop a short motif through a song in Cubase (sequence, inversion, rhythmic displacement, augmentation, fragmentation, register and harmony changes) so each section varies it instead of repeating it, and hear the variants in place. |
| [cubase-orchestrate](skills/cubase-orchestrate/SKILL.md) | Turn a piano or keyboard sketch into idiomatic, playable parts for strings, woodwinds and brass in Cubase, keeping protected melody and bass. |
| [cubase-performance-realism](skills/cubase-performance-realism/SKILL.md) | Make programmed MIDI parts in Cubase sound played (velocity shapes, timing feel, note lengths, CC 1 and CC 11 dynamics, articulations) by first finding what sounds mechanical, then trying the smallest changes and hearing them against the original. |
| [cubase-phrase-to-part](skills/cubase-phrase-to-part/SKILL.md) | Turn a hummed, sung, played or beatboxed phrase into an editable MIDI part in Cubase (melody or drums), keeping the intended phrasing. |
| [cubase-preset-by-role](skills/cubase-preset-by-role/SKILL.md) | Choose an instrument preset by how it plays in the song (attack, decay, register, room for the vocal), auditioned in Cubase. |
| [cubase-rebuild-reference](skills/cubase-rebuild-reference/SKILL.md) | Rebuild a passage of a stereo recording or stems as separate, editable Cubase tracks (drums, bass, chords, lead, answers). |
| [cubase-reharmonize](skills/cubase-reharmonize/SKILL.md) | Offer two or three alternative chord paths for a section (substitutions, a new bass line under the same tune, a key change into a section), write them on Cubase's chord track and compare them by ear against the original while the melody stays fixed. |
| [cubase-rhythm-section](skills/cubase-rhythm-section/SKILL.md) | Write a bass line and a drum part that fit an existing chord progression and groove in Cubase, lock the bass to the kick, and check the pocket by ear. |
| [cubase-score-to-picture](skills/cubase-score-to-picture/SKILL.md) | Fit music to picture cues in Cubase. |
| [cubase-song-audition](skills/cubase-song-audition/SKILL.md) | Compare versions of the same song moment (choruses, hooks, verses, endings) in Cubase blind and level-matched, in separate passes - first the audio alone, then against the brief, then in another order with an unchanged control - place every weakness at a time in the clip, narrow its cause with one counter-test, and return keep, change, equal or undecidable with one concrete revision to try. |
| [cubase-song-session](skills/cubase-song-session/SKILL.md) | Run a songwriting session in Cubase from a brief to chosen, comparable versions of a song's key moment and onward to a full form, the way a writing camp works - several short attempts, a separate blind listening session, then focused work by the right skill on what holds the best draft back. |
| [cubase-synth-match](skills/cubase-synth-match/SKILL.md) | Move a synth sound toward a reference (attack, filter, decay, space) through short, reversible, level-matched listening trials on the plug-in's real parameters. |
| [cubase-take-coach](skills/cubase-take-coach/SKILL.md) | After a recorded take, listen to the confirmed passage in context and give one concrete performance note (or none for a clean take). |
| [cubase-topline](skills/cubase-topline/SKILL.md) | Write melody candidates (a vocal topline or an instrumental lead) over an existing chord progression in Cubase, shaped by contour, range and phrase, optionally set to given lyrics with their stresses, and compare them by ear. |
| [cubase-transitions](skills/cubase-transitions/SKILL.md) | Design and audition ways into a section (drum fills, breaks, rests, delay or reverb throws) and check the landing by ear in Cubase. |
| [cubase-vocal-arrangement](skills/cubase-vocal-arrangement/SKILL.md) | Plan doubles, backing harmonies and vocal answers around an existing lead, with recording cues and editable guide MIDI. |
| [cubase-vocal-direction](skills/cubase-vocal-direction/SKILL.md) | Turn a melody and its lyrics in Cubase into a sung demo with a synthetic voice (Synthesizer V Studio through sing_melody), check that every syllable sits on its note, listen for words, stress, breath and range, and direct the performance section by section (tension, breathiness, loudness, vibrato), comparing versions blind. |

## About this repository

It is generated from [johannhartmann/cubase-mcp](https://github.com/johannhartmann/cubase-mcp) (version 1.0.0); issues and
changes belong there. The skills are unchanged copies. `plugin.json` and `mcp.json` follow the
[Agent Plugins](https://agent-plugins.org) format; `.claude-plugin/`, `.mcp.json`, `mcp_config.json` and
`gemini-extension.json` say the same for clients with a format of their own.

License: Apache-2.0. Cubase is a trademark of Steinberg Media Technologies GmbH. This project is not affiliated with
Steinberg.
