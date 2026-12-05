# Notes — One Line, No Mercy: Roast Your Wi-Fi

Brief: one line, at most 180 characters, roasting your own Wi-Fi and how it
betrays you (dropouts, lies about full bars, router that only works in one
corner). Judge reads lines pairwise and picks the harder, funnier burn.

## Judge filter (local estimate, not the real judge)

Ran `judge_text.py --pairwise --max-chars 180` with the exact brief on
5 candidates (Ollama qwen2.5:7b; one candidate fell back to heuristic):

- 93/100 — "My Wi-Fi shows five bars and drops the call anyway — a liar with perfect posture and no spine, strong only in the one corner I never sit in." (140 chars, ollama)
- 93/100 — "My router only works in one corner of the flat, like a cowardly bouncer who lets the signal in, watches it die, then swears it never saw it." (140 chars, ollama)
- 93/100 — "My Wi-Fi betrays me on schedule — full bars for the screenshot, dead the second the call matters, loyal only to the corner behind the couch." (140 chars, ollama)
- 93/100 — "My router has range of exactly one chair: move two steps and five bars become a memorial to a signal that never intended to help me." (132 chars, ollama)
- 76/100 — "Five full bars, zero loading: my Wi-Fi doesn't drop the connection, it stages its funeral mid-sentence and bills me monthly for the flowers." (140 chars, heuristic fallback)

Pairwise top-2 winner: A (the five-bars/no-spine line). Verdict: submit.
Top score 93 >= 60, so no revision round needed.

## Verification

`python3 main.py` run twice: byte-identical output (sha256
530ffa0b094872ce77636c81885f810d4f57c282f8d3ff2118d83610018f524f),
exactly one line, 140 characters.
