---
name: feedback-voice-lively-and-script-updates
description: "Jacob, 2026-11-29: 'make sure the voice is lively' (done as stability 0.35 on the flow node plus [excited] and [curious] tags and two capitalised words, then 1.20x); he also replaced a script two minutes after sending it ('Actually stop', then 'This is the actual script a updated one'), so the first takes were dropped unheard"
metadata:
 node_type: memory
 type: feedback
 originSessionId: session_01Vdcs8JjbQgcpf8ZNR6A85H
 origin: cloud session (claude.ai/code), written straight to the Drive brain on 2026-11-29; adds only, deletes nothing
 modified: 2026-11-29T19:10:00Z
---

## What he said (2026-11-29)

- With the camshaft script: "Here is another script upload 1.20x to the drive of it. Also make sure the voice is livly".
- Two minutes after the first takes were generated: "Actually stop", then "This is the actual script a updated one:" with a rewritten script built on questions ("So what does it do?", "Why egg shaped?", "Why should you care?") and a new closer ("Same engine. Different animal.").

## What "lively" was done as (his verdict still open)

- The connector's speech tool has no settings, but the flow node does: `creative_update_node` with `model_parameters.voice_settings.stability = 0.35` (the schema says about 0.3 for more varied takes, 0.7 and up for steadier; mood comes from the tags). Then `creative_run_flow_nodes` on that node, two takes. Check the node with `creative_get_flow_node` before running; it shows the prompt and the settings.
- Script side: `(excited)` on the opening line, `(curious)` on the first question, `(excited)` on the turn ("So what happens when you change it?"), and `*camshaft*` and `*animal*` as the two capitalised words. Three directions in 143 words.
- Then the house 1.20x with `vofit.py`. Delivered as Drive `VIDEO/finished/Camshaft, different animal - VO - completed 2026-11-29` (folder id 1za5TVL-B7eGnuWEajhvg2x_wGQSWU8TK), takes 42.6 and 42.2 s, 1,680 credits. The dropped first wording cost 1,634 credits and was never downloaded.

## Rule

- "Lively" means stability down to 0.35 plus two or three energy tags on the hook and the turn, not a faster tempo. If he likes it, it is the default for explainers; if not, change one thing (stability back to 0.5, or fewer tags), never both.
- When a script arrives, start at once as before, but if a second message lands within a few minutes, stop and read it before spending more credits. He revises in the chat.
- A script built on questions lifts on its own; the voice rises on every "?".

## Why

The instant clone at stability 0.5 reads flat and slow. The tempo fix (1.20x) handled slow; this handles flat. He noticed the flatness himself.
