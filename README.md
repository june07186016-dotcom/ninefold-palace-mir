# Meditations of the Ninefold Palace: A Music Data Analysis

This repository holds a single-track music information retrieval (MIR) study of my graduation composition, Meditations of the Ninefold Palace: an instrumental piece in F minor, 300.75 s long, whose roughly 70 tracks mix a live-recorded erhu with MIDI instruments (xiao, dizi, guzheng, yangqin, strings, piano, drums, and synthesizers). The analysis asks how much of the structure written into the piece an algorithm can read back from the audio alone. Every estimate is checked against the ground truth in my Logic Pro project: the key, the tempo track, the time signature, and my compositional segmentation. The split this analysis reveals holds beyond music: automated story segmentation of news text, scene-boundary detection in short video, and chapter recognition in podcasts each face the same division between surface features and structure carried by temporal intent.

▶ Listen to the piece: https://cdn.jsdelivr.net/gh/june07186016-dotcom/ninefold-palace-mir@main/listen.svg

▶ Stream it on NetEase Cloud Music: https://163cn.tv/boq6AzXT

## Main Findings

1. **Stereo field.** The width arc follows the form. The introduction is the narrowest part (36.5%) and the climax the widest (46.1%). The widest moment of the whole piece is the closing breath at 297.7 s (60.2%), where the last breath of the xiao keeps sounding on the sides after the pitched notes end.
2. **Key and tonality.** Full-piece chroma matched against 24 Krumhansl-Kessler key templates returns F minor as the closest key (correlation 0.871), matching the project. The highest-scoring major key, G♯ (0.625), is exactly the relative major of F minor.
3. **Tempo.** The estimated tempo curve deviates from the Logic tempo track by 1.14 BPM on average, and by 0.90 BPM after removing the ten windows near the tempo changes. Without the ground truth, a naive whole-piece estimate would report 161.5 BPM, exactly double the true tempo, by mistaking eighth notes for quarter notes.
4. **Loudness.** The RMS curve forms an arch. The energy peak falls in the 75 BPM passage rather than in the fastest 86 BPM passage: tempo leads and energy lags by about 50 s.
5. **Structure.** Novelty-based boundary detection on a log-mel self-similarity matrix finds the two timbre-change boundaries (26 s and 217 s, each reported a few seconds early) but misses the two tempo-change boundaries (96 s and 163 s), which only the tempo track can supply. The two kinds of boundary correspond to the two ways of changing a piece while composing: changing the timbre, or changing the groove. The chroma SSM comes out almost entirely white, and the whiteness is itself a finding: the piece stays in F minor throughout, so harmony does not differentiate sections.
6. **Part comparison.** Five parts compared along six acoustic features show that the recapitulation (Part A1) is a variation of Part A rather than a copy: its high-frequency share is 15 times that of A (0.07% to 1.06%) and its noisiness 13 times, from the handpan ornaments. Second 96, where the time signature changes and the drums and piano broken chords enter, is the moment of greatest change in the piece.

## Repository Contents

- `MIR_Analysis.ipynb`: the complete analysis in the same order as the report: data checks and time alignment, stereo field, key, tempo cross-check, loudness, automatic structure segmentation, and part comparison, with all code, figures, and outputs.
- `Meditations of the Ninefold Palace(九阙沉吟).m4a`: the audio used in the analysis (AAC-transcoded version, 48 kHz stereo, 300.75 s).
- `MIR Analysis Report.pdf`: the formal report. Section 3 surveys the methods, Section 7 is the development log, and Section 9 is the statement of AI use.

## Reproduction

The notebook loads the audio by the file name `Meditations of the Ninefold Palace(九阙沉吟).m4a` from its own folder.

1. Open `MIR_Analysis.ipynb` in Google Colab (or run it locally with Jupyter).
2. In Colab, upload the m4a file to the runtime so that it sits at the path `Meditations of the Ninefold Palace(九阙沉吟).m4a`.
3. Run all cells from the top.

## Division of Work

The research question, the design of the six analysis dimensions, the provision and verification of the project ground truth, and the musical interpretation of every result were done by me as the composer. The code was implemented with AI collaboration. The method survey in Section 3 and the development log in Section 7 record the decisions made along the way, and the statement of AI use is Section 9 of the report.
