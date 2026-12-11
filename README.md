# Rewrite the Past

A chord progression editor that runs entirely in your browser: write chords, let a model continue them, and replace a
chord with others that keep what the model expects next.

**Open it: https://tiagoft.github.io/chordapp/**

The page and the models are **generated**; do not edit them here. They come from
[chordLM](https://github.com/tiagoft/chordlm) (code) and
[tiagoft/chordlm on Hugging Face](https://huggingface.co/tiagoft/chordlm) (models, CC BY-SA 4.0). `source.json` lists
the checksum of every model file this site was built from.

To update it from a clone of chordLM:

```bash
uv run python -m chordlm.app site --check                  # is it out of date?
uv run python -m chordlm.app site --directory ../chordapp --push
```
