# Authoring-only provenance and task rationale
This file is not part of the evaluator’s input directory.

## Video and instrument identity
The contributor-supplied file is a 54.5-second silent excerpt of a five-device performance; SHA-256:
`52bbd84550f4b2886e8175bd0fa7520d869422c5b2892197dcf68a1acc8d1765`.
It was not re-encoded. The four outer calculators are visually identified as Jialingtong AR-7778, while the centre model is Deli No. 1526. Printed maker/model marks are intentional physical evidence, not the performer’s identity. An AR-7778 player describes its nominal fixed scale and possible tuning variation in [this interview](https://realsound.jp/tech/2022/11/post-1167778_2.html); the Deli 1526 electronic-keyboard mode is discussed by [users](https://zhidao.baidu.com/question/453228549.html). The exact pitches on each individual instrument and full Deli absolute pitch mapping have not been calibrated independently. The date LCD may stay static in musical mode; this is not evidence that the physical keys lack a stable pitch mapping.

## Ground truth and alias policy
The reference name comes from the contributor's original GT, which agrees with the publicly listed source title. Warner Music Japan [identifies the Chinese adaptation as a cover of the Japanese composition](https://wmg.jp/lajiao/news/85149); the Japanese [catalogue entry](https://wmg.jp/takahashiyu/discography/12547) confirms the original Japanese title, and [Apple Music's metadata](https://music.apple.com/us/song/898858157) supplies its Romanised title. The English title is corroborated by official performing artist JJ Lin [in the public title/credits](https://www.youtube.com/watch?v=-SpIDj9XbvM). Only metadata, not music audio, score, or notation, was used from these external sources.
The original reference is unchanged. The verifier accepts the reference's Traditional character variant, pinyin, original Japanese title and its kana/romanisation, recognized English title and pre-existing exact bilingual alternatives. Unsupported loose literal translations have been removed; duplicate normalized aliases are harmless, but the redundant spaced/unspaced pinyin entry was consolidated. Artist names, unrelated guesses, and arbitrary additions are rejected. The answer is the composition, not a particular recording edition or performer.
The original source clip's audio and complete note-by-note ground truth were not supplied and have not been independently evaluated. Do not claim an audio-verified transcription or a mathematically exhaustive nearest-alternative study.

## Private media inspection
FFprobe found one video stream, 1440x496, 30 fps, 1635 frames, duration 54.5 s; no audio track, subtitle track, attachments or source URL/IDs in container tags. Uniformly spaced preview frames plus the final frame show the hands, physical instrument markings and tabletop; no face, uploader overlays, score or lyrics were seen. This is sampled review, not a guarantee about every pixel. The original clip bytes are unchanged. The official validator's media probes supplement the visual checks.

## Rights and evaluation
The solver-facing directory contains only the original silent video and the instruction. The actual source ID, title alias list, credits and authoring evidence remain outside it.
Media provenance and attribution follow the VLE Bilibili-Academic-Research convention; see NOTICE. The original copyright remains with the respective rights holders. The contributor completed an offline GPT-6.3-Astra (xhigh) evaluation using Harbor and Codex; the completed run scored 0 with a valid, incorrect title. See [FRONTIER_SELF_EVALUATION.md](FRONTIER_SELF_EVALUATION.md).
