# Nepali image captioning

Generating image captions in Nepali by finetuning Microsoft's GIT
(GenerativeImage2Text) model.

> **Status: planned. No code has been committed yet.**
>
> This repository currently holds only this README. It is public because the
> problem is worth stating, not because there is anything to run. If you are
> looking for finished work, see
> [qwen3-quantization](https://github.com/anilgithub-7/qwen3-quantization),
> [ragforge-pdf](https://github.com/anilgithub-7/ragforge-pdf) or
> [archivist](https://github.com/anilgithub-7/archivist).

## Why this problem

Image captioning models are trained almost entirely on English. Nepali has
roughly 30 million speakers and close to no captioning resources, so a model
that describes a photograph in Nepali has to be built rather than downloaded.

The interesting difficulty is not the vision half, which transfers well. It is
that Nepali is **morphologically rich** — case, number and honorific level are
carried by suffixes rather than word order — so a caption decoder trained on
English word patterns produces grammatical nonsense even when it identifies
every object correctly. Translating English captions into Nepali inherits the
same problem, and inherits the translator's errors on top.

## Intended approach

1. **Data.** Assemble image-caption pairs with Nepali text, whether
   human-written or carefully machine-translated and then reviewed. The
   45,000-pair figure in the original description was a target, not a dataset
   in hand.
2. **Baseline.** GIT-base captioning in English, then machine translation to
   Nepali. Weak, but it establishes the number to beat.
3. **Finetune.** Replace the decoder's tokenizer with one that handles
   Devanagari properly, then finetune GIT on the Nepali pairs.
4. **Evaluate.** BLEU and CIDEr against held-out captions, plus human judgement
   on grammaticality — automatic metrics reward word overlap and will not
   notice wrong case endings.

## Honest risks

- **Data is the whole project.** Without several thousand reviewed Nepali
  captions there is nothing to finetune on, and assembling them is most of the
  work.
- **Tokenization.** Many multilingual tokenizers split Devanagari into
  near-character fragments, which wastes context and hurts generation.
- **Evaluation.** BLEU on a morphologically rich language is a poor proxy for
  quality; a caption can score well and read as broken Nepali.
