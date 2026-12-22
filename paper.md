# A Recognition-Error-Tolerant Method for Locating Edits Between Two Versions of a Video Based on Pinyin Script Anchors and Audio Confirmation

Ruoxi Deng^a^, Jiawei Luo^b,\*^, Mengting Huang^b^, Zhiyuan Peng^c^

^a^ School of Journalism and Communication, Yizhou University of Media and Communication, Chengdu 611730, China\
^b^ School of Computer Science and Engineering, Yizhou University of Media and Communication, Chengdu 611730, China\
^c^ Jinxiu Rongmei Technology Co., Ltd., Chengdu 610041, China

\* Corresponding author. E-mail address: luojw@yzumc.edu.cn (J. Luo).

**Teaching example: the authors, institutions, dataset and results in this paper are fictional.**

## Abstract

Checking an edited video against its earlier version is a routine step in institutional video production, and the speech script is the channel that shows best whether the edited video now says something different. Often, however, the scripts of both versions exist only as the output of a speech recognizer, whose errors are not the same in the two versions, and the edits cut, insert, move and speed up parts of the timeline, so it is not even known which parts of the two scripts correspond. A plain comparison of the transcripts therefore reports many differences that nobody made, and alignment by frames alone fails where the picture is static, as in lectures. This paper addresses the problem of locating the edits between two versions of a video when the scripts are available only as recognizer output, and its solution rests on two observations. About half of Mandarin recognition errors are homophones, which vanish in toneless pinyin, so pinyin trigrams can anchor the alignment where the transcripts disagree: pooled with frame fingerprints, they vote for time offsets at five playback speeds, and dynamic programming chains the resulting lines into the edited timeline. And a real change of the words changes the sound, whereas a recognition error does not, so a difference between the aligned scripts is accepted only when its phonetic cost exceeds what recognition errors produce or when the audio of the same span has changed as well. Picture and audio changes inside the aligned parts are separated from re-encoding noise by models fitted to the pair. In real runs on 400 calibrated replays of four genres of Chinese videos with 1,428 edits of sixteen types and transcripts with 6.8% character errors, the method found 92% of the edits at a precision of 0.90 (F1 0.91), against at most 0.72 for five baselines, and reported 0.75 items per unedited copy where transcript comparison reported more than five. In an ablation, the timeline F1 fell from 0.75 to 0.33 without the pinyin anchors, and as the recognition error rate rose to 15%, the F1 on changed words fell only from 0.87 to 0.84. Typing the edits (typed F1 0.64) and finding small blurs and subtitle corrections remain the main weaknesses.

*Keywords:* Video version comparison; Edit localization; Speech recognition errors; Pinyin; Script alignment; Cross-modal verification; Copy segment localization; Converged media

## 1. Introduction

Online video has become the main channel through which Chinese institutions reach the public. By December 2025, 1.074 billion people, 95.4% of China's internet users, watched short videos [1]. County-level converged media centres publish daily news clips, universities publish recorded courses, government service halls explain new procedures in short notices, and village cooperatives sell their produce through promotion videos. Few of these videos are finished in one pass. An editor shortens a reporter's cut, a teacher re-records part of a lecture after students point out an error, a notice is corrected when a date changes, and a promotion video is re-cut for another platform. Each revision is typically made by one person and checked by another. In the terms of this paper, an editor A edits the video and a reviewer B, who holds the previous version, receives the new one and has to find out which parts were modified: what was cut or added, what was covered or blurred, and above all whether anything said in the video now says something different.

Watching the two versions side by side is slow and unreliable, and comparing them frame by frame stops working as soon as the timeline changes. A single cut shifts everything after it, so a comparison at equal timestamps reports the whole remainder as changed. Re-encoding by an editing tool or a platform changes every pixel; frame rates and picture sizes change; an edited copy may have been compressed twice. The most consequential edits are often the least visible. Cutting one character such as 不 ("not") out of a sentence, or re-dubbing the number in a price or a date, changes what a video asserts while its pictures stay almost the same. Partially fake audio of this kind, in which a few words of a real Mandarin utterance are replaced by synthesized speech, defeats detectors that recognize fully synthetic speech without difficulty [2, 3]. In talking-head material such as lectures and announcements, consecutive frames are also nearly identical, so the picture alone cannot tell where a cut was made. B therefore has to check the script, that is, what is said, as well as the pictures.

Existing tools each cover part of this task. Video copy detection and copy segment localization find the segments that two videos share [4, 5, 6], and their temporal alignment techniques, such as temporal networks and Hough voting over time shifts [7, 8], are close to what is needed to follow a timeline through its cuts. They report what is shared, however, not what changed inside the shared parts, and they ignore the soundtrack and the speech. Passive video forensics detects deleted frames or removed objects in a single video without a reference [9, 10]; that is a harder problem than the one B faces, and it does not say what the earlier version contained. Comparing transcripts with a text difference algorithm [11] is the obvious way to check the script, but automatic transcripts of internet speech still contain close to 7% character errors even with a strong recognizer [12, 13], and a plain diff of two transcripts reports many differences that nobody made.

These observations define the problem studied in this paper. The script is the channel that shows best whether a video now says something different, and in a static shot it is also the only one that still tells one moment from another. Often, however, it exists only as recognizer output, whose errors need not fall on the same characters in both versions. Two difficulties follow that a text comparison cannot resolve. The scripts of the two versions must be aligned although the timeline has been cut, extended, reordered or sped up and the transcripts disagree where nothing was edited; and each difference between the aligned scripts must be judged an edit or a recognition error, although the two look alike as text. The problem, then, is to locate the edits between two versions of a video, on the timeline and in the picture, sound and words of the parts they share, when the scripts are available only as recognizer output, without reporting recognition errors or re-encoding noise as edits.

The solution proposed here rests on two observations. First, about half of Mandarin recognition errors are homophones, which disappear when the script is written in toneless pinyin, and a sentence yields so many pinyin trigrams that the remaining errors leave most of them intact. Pinyin trigrams can therefore anchor the alignment of the two scripts and, pooled with frame fingerprints, carry it through static shots in which the frames are ambiguous. Second, a real change of the words changes the sound, whereas a recognition error does not. A difference between the aligned scripts can therefore be accepted when its phonetic cost exceeds what recognition errors produce or when the audio of the same span has changed, and rejected otherwise. The method built on these observations aligns the two versions jointly from frames and pinyin script anchors, reads the timeline edits off the alignment, and checks the picture, the audio and the script inside the shared parts, with re-encoding noise separated from edits by models fitted to the pair. The study asks whether the pinyin script anchors keep the alignment correct where frames alone fail, whether the audio-confirmed comparison keeps the real changes of the words while rejecting recognition errors, and how well the whole method finds and types the edits compared with existing tools. The contributions are as follows.

(1) A recognition-error-tolerant joint alignment of two versions of a video. Script anchors made of toneless pinyin trigrams and frame fingerprints vote together for time offsets at five playback speeds; the candidate lines are chained over the edited timeline by dynamic programming, bridged and divided where pictures and words agree, and cuts, trims, insertions, replacements, moves and speed changes are read off the chained segments.
(2) An audio-confirmed comparison of recognized scripts within a cross-modal localization stage. The aligned scripts are compared on pinyin with a phonetic edit cost, and a difference is accepted when its cost is high or when the audio of the same span has changed; picture differences are normalized by a colour model and a coding-noise model fitted to the pair and typed by a random forest, and audio differences are normalized by their own robust scale.
(3) An evaluation on calibrated replays of four genres of Chinese videos (news, lectures, government notices and agricultural promotions) with sixteen kinds of edits whose ground truth is known by construction. It compares the method with five baselines and isolates the two observations in an ablation and in a sensitivity study of recognition errors.

Section 2 reviews related work. Section 3 defines the problem and gives an overview of the method. Section 4 presents the joint alignment and Section 5 the localization of modifications. Section 6 describes the implementation and the experimental setup, Section 7 reports the results, Section 8 discusses them and their limitations, and Section 9 concludes.

## 2. Related work

### 2.1 Video copy detection and copy segment localization

Copy detection asks whether two videos share content and, at the segment level, which parts. Tan et al. embedded temporal consistency into a network of frame matches and solved partial alignment as a network-flow problem [7]. Douze et al. matched frames with a compact local-descriptor index and let each match vote for its time shift in a one-dimensional Hough histogram, whose peaks give the offsets of copied segments [8]. Chou et al. indexed spatiotemporal patterns for web-scale filtering and localized near-duplicate segments by dynamic programming that tolerates time shifts [14]. Jiang et al. showed with VCDB, 528 annotated videos containing 9,236 copied segment pairs, that methods which are almost perfect on simulated copies perform poorly on real partial copies [4]. He et al. collected VCSL from Bilibili and YouTube, with 167,508 copied video pairs and 281,182 copied segments, and compared temporal networks, dynamic programming, Hough voting, dynamic time warping and learned alignment under a copy-overlap-aware protocol [5]; their TransVCL network learns the frame similarity matrix with self- and cross-attention and reaches an F-score of 66.51% on VCSL [6]. The frame descriptors behind these systems range from learned image copy descriptors [15] to compact robust hashes built from low-frequency DCT coefficients [16]. All of these methods answer the question of which segments are copies. Differencing needs the complement, the parts that are not shared, and also the changes inside the shared parts. Moreover, the edits that matter most here, such as a cut of less than a second or a re-dubbed number, are far below the granularity at which copy segments are annotated.

### 2.2 Passive video forensics

Passive forensics examines a single video for traces of tampering. Li and Huo detected frame deletions from the variation of optical-flow orientation on moving objects and reported a true positive rate of 90.12% at a false alarm rate of 7.71% on 324 real-world videos [9]. Pu et al. made inter-frame forgery detection robust to brightness changes and camera jitter and detected deletion, insertion, replacement and copy-move with a precision of 0.8968 [17]. Yang et al. detected and localized object removal with a three-branch spatiotemporal network, classifying more than 99% of frames correctly [10]. Without a reference such methods have to infer a change from its traces. When the earlier version is available, as it is to B, the question becomes a different one: every change must be found and described, including changes that leave no trace, such as a cut on a sentence boundary or replaced background music.

### 2.3 Image differences, change detection and visibility

Comparing two synchronized frames is a standard step in quality control, usually with the structural similarity index, which compares luminance, contrast and structure in local windows [18]. How visible a difference is depends on the content around it: the just-noticeable-difference model of Wu et al. raises the threshold in disorderly regions, where the visual system cannot predict the content [19]. The same holds for coding noise, which concentrates at edges and in texture, and the noise model of Section 5.1 follows this observation. Change detection between two co-registered remote sensing images has moved to learned bitemporal features, as in the transformer of Chen et al. [20], and image difference captioning describes in words how two similar images differ [21]. In fast-cut short videos, segment boundaries coincide with shot boundaries, for which Zhu et al. released the SHOT dataset and the AutoShot detector [22].

### 2.4 Speech recognition, scripts and audio matching

Mandarin recognition has become accurate and fast enough to transcribe every version of a video. Paraformer predicts the number of output tokens and decodes them in parallel, matching an autoregressive transformer on AISHELL-1 at more than ten times the speed [23, 24], and the FunASR toolkit adds character timestamps with an average shift of 71.0 ms [12]. On the internet and meeting test sets of WenetSpeech [25], however, its industrial model still makes 6.74% and 6.97% character errors [12, 13]. Many recognition errors in Mandarin are homophones: for the hypotheses of a distilled Whisper model in the ChineseHP benchmark, the pinyin error rate is well below the character error rate, for example 6.37% against 11.97% on WenetSpeech test_net and 1.46% against 5.84% on AISHELL-1, which is why adding pinyin helps language models correct them [26]. Narration is also not a description of the picture: Han et al. found that only 30% of the narration sentences in their annotated instructional videos could be aligned with the visual content [27]. The script is therefore a channel of its own and has to be compared as such. For audio, Wang matched constellation hashes of spectrogram peaks and identified a recording by a peak in the histogram of their time offsets [28], the same voting idea that Section 4 applies to frames and words. Partially fake audio, in which a few words of a real utterance are replaced so that the meaning changes, is the hardest case for spoofing detectors [2, 3], and it is exactly the kind of modification a reviewer must not miss.

### 2.5 Summary and research gap

Copy localization follows a timeline but relies on distinctive frames and reports only what is shared; passive forensics looks at one video without a reference; image differencing assumes that the frames are already paired; and transcript comparison cannot tell an edit from a recognition error. The methods reviewed here do not use the recognized script to align two versions of a video, and none of them checks a difference between two transcripts against the sound. These two gaps are the subject of this paper: the first is closed by the pinyin script anchors of Section 4, the second by the audio-confirmed script comparison of Section 5.3.

## 3. Problem formulation and overview

### 3.1 Versions, edits and the edit report

We call the earlier version of a video A and the edited version B, after the editor A who made the changes and the reviewer B who checks them; each version consists of frames, a soundtrack and a script. The script is the sequence of spoken characters with their times, taken from subtitle files when the editing project provides them and otherwise from a speech recognizer with timestamps such as FunASR [12]. Write $t_A$ for time in A and $t_B$ for time in B.

A piece of A that survives in B is a kept segment. It occupies an interval $[\beta^0_k, \beta^1_k]$ of B and maps time linearly,

$$t_B = s_k\, t_A + o_k, \qquad s_k \in \mathcal{S} = \{1, \tfrac{4}{5}, \tfrac{2}{3}, \tfrac{1}{2}, \tfrac{4}{3}\}, \tag{1}$$

where $o_k$ is the offset and $1/s_k$ the playback speed (1, 1.25, 1.5, 2 or 0.75, the presets of common editing tools). The set of kept segments determines the operations on the timeline: a part of A covered by no segment was cut (a trim if it lies at either end of A), a part of B covered by no segment was inserted, a cut and an insertion between the same neighbours form a replacement, a segment that breaks the order of A was moved, and a segment with $s_k \neq 1$ had its speed changed.

Inside kept segments, the editor may have modified the picture locally, by adding a sticker, logo or caption, correcting a burned-in subtitle, blurring or pixelating a region, or removing an object, or globally, by colour grading or reframing (a punch-in zoom). The audio may have been re-dubbed (words replaced), re-voiced (the same words spoken again), muted or bleeped, or given different background music. The script changes with re-dubbing and muting, and also with cuts. Every version further passes through nuisance transformations that are not edits: re-encoding at another quality, possibly twice; scaling to another picture size; conversion to another frame rate; small level shifts; and audio coding at another bit rate and sample rate with a gain change. They must not be reported, and neither must the differences between the two scripts that come from recognition errors.

The method outputs an edit report: a list of items, each with a type, an interval on A and/or on B, a region track for local picture changes, and the old and new words for script changes. Table 1 lists the sixteen types with the families they belong to.

Table 1. Edit types of the report, with the parameters used to generate them in the replays of Section 6.

| Family | Type | Meaning | Parameters in the replays |
|----------|------|------------------------------------------|-------------------------------------------|
| Timeline | DEL | part of A cut | whole sentence, 1-6 characters, or 0.5-6 s |
| Timeline | TRIM | head or tail of A cut | 0.5-3 s |
| Timeline | INS | new material inserted | 2-8 s of another video of the genre |
| Timeline | REP | part of A replaced by new material | 1-2 sentences, new length 0.7-1.3 times |
| Timeline | MOV | part of A moved | 1-2 sentences, at least 5 s away |
| Timeline | SPD | playback speed changed | 3-10 s at 1.25, 1.5, 2 or 0.75 |
| Picture | OVL | sticker, logo or caption added | 2-10 s or whole video |
| Picture | SUB | burned-in subtitle corrected | one sentence, one slot changed |
| Picture | BLUR | region blurred or pixelated | face, plate, sign or tag, 1-8 s |
| Picture | REM | object removed | person, vehicle, sign or product, 1-8 s |
| Picture | COL | colour graded | 2-10 s or whole video |
| Picture | ZOOM | reframed (punch-in) | scale 1.12-1.35, 2-10 s |
| Audio | DUB | words re-dubbed | one slot (number, date, name, negation) |
| Audio | VOICE | sentence re-voiced | one sentence, other pitch and timbre |
| Audio | MUTE | words muted or bleeped | 1-6 characters |
| Audio | MUS | background music replaced | 5-25 s or whole video |

### 3.2 Overview

Fig. 1 shows the three stages. Stage 1 extracts fingerprints from both versions: a 64-bit hash and a 16x9 thumbnail for each analysis frame, log-mel spectra of the soundtrack, and pinyin keys of the script. Stage 2 aligns the versions jointly from frame seeds and pinyin script anchors and reads off the timeline operations (Section 4). Stage 3 examines each kept segment for picture, audio and script modifications and lets the channels check one another, the audio confirming or rejecting each script difference, before the items are merged into the report (Section 5). Pictures are analysed at 160x90 pixels and 10 frames per second, sound at 16 kHz.

![](figures/fig1_overview.png){width=92%}

Figure 1. Overview of the method. Fingerprints of the original A and the edited B are aligned jointly; the kept segments carry the time mapping of Eq. (1) to the localization stage, which examines picture, audio and script inside them; both stages feed the edit report.

## 4. Joint alignment of frames and pinyin script anchors

### 4.1 Frame fingerprints and seeds

Each analysis frame $f$ is reduced to its luma, resampled by area averaging to 32x32 pixels and transformed by a two-dimensional DCT with coefficients $c_{uv}(f)$. Its hash takes one bit per low-frequency coefficient,

$$h_{uv}(f) = \mathbb{1}\!\left[c_{uv}(f) > \operatorname{med}_{(u',v') \neq (0,0)} c_{u'v'}(f)\right], \qquad 0 \le u, v < 8, \tag{2}$$

and its thumbnail is the 16x9 luma image $y(f)$, centred and normalized, $z(f) = (y(f) - \bar y(f)) / \lVert y(f) - \bar y(f) \rVert$. The hash tolerates coding noise and scaling, and the thumbnail, being normalized, tolerates brightness and contrast changes. A frame $b_j$ of B and a frame $a_i$ of A form a seed when their hashes differ in at most 16 bits, their thumbnails have cosine similarity $z(a_i)^\top z(b_j) \ge 0.70$, and the similarity is within $\delta = 0.01$ of the best for $b_j$. Let $N_j$ be the set of such frames. In a static shot, such as a lecturer in front of a slide, $N_j$ is large and says little about where $b_j$ came from, so each seed is weighted by

$$w_{ij} = \frac{\max_{l} z(a_l)^\top z(b_j)}{|N_j|}, \qquad |N_j| \le 25, \tag{3}$$

and a frame with more than 25 equally good matches, or with almost no contrast, contributes no seed at all. The total weight a frame of B can give is thus at most one, and only distinctive frames give it to a single time. Seeds of frames with at most four equally good matches are called distinctive; Section 4.3 uses them to place lines and their ends.

### 4.2 Pinyin script anchors

Frames tell nothing in a static shot, but the words do. The recognized characters of both versions are converted to toneless pinyin, so that a recognizer that hears 七 in one version and 期 in the other still produces the same key *qi*. Every trigram $q$ of consecutive keys that occurs $n_A(q)$ times in A and $n_B(q)$ times in B, with $n_A(q)\,n_B(q) \le 9$, gives anchors at the midpoints of all its occurrence pairs, with weight

$$w_q = \frac{\lambda_s\,\big(\tfrac{1}{2} + \tfrac{1}{2}\,\mathrm{idf}(q)\big)}{n_A(q)\, n_B(q)}, \qquad \mathrm{idf}(q) = \frac{\ln\big((N+1)/(\mathrm{df}(q)+1)\big)}{\ln(N+1)}, \tag{4}$$

where $\lambda_s = 1$ puts a unique trigram on a par with a distinctive frame, and $\mathrm{df}(q)$ counts the scripts of an archive of $N$ earlier videos that contain $q$. In the experiments the archive consists of the $N = 24$ recognized scripts of the development originals (Section 6.2), which share their templates with the reported ones. Set phrases such as 大家好 or 下面我们来看 occur in many videos of a genre, and inserted material from another video of the same series shares them with A; the archive weight keeps such phrases from pulling the inserted material onto a wrong place in A, while the half that does not depend on the archive keeps them useful in static shots, where they may be the only evidence. Anchors with a weight below 0.05 are dropped, and all script anchors count as distinctive. A sentence of 15 characters yields about 13 anchors, which pin its position to within the timestamp error of the recognizer.

### 4.3 Offset voting and candidate lines

Frame seeds and script anchors are pooled into one set of weighted points $(t_A, t_B, w)$. For every speed $s \in \mathcal{S}$, each point votes for the offset $o = t_B - s\,t_A$ in bins of 0.1 s, as in temporal Hough voting [8, 28]. Peaks with a weight of at least 2 after smoothing over three bins are taken from two histograms, one of all points and one of distinctive points only: in a static shot the ambiguous seeds of a long segment spread over neighbouring offsets and can hide the peak of a short segment next to it, which the sharp offsets of distinctive points still show. The offset of a line is the weighted median of the distinctive points within 0.15 s of the peak. These points, sorted by $t_A$, are split wherever two neighbours are more than 2.5 s apart; each run becomes a candidate segment whose ends are set by distinctive points and whose score is the summed weight of all points within 0.15 s of the line between those ends. A line with $s \neq 1$ must span at least 3 s with fifteen distinctive points and must not be explained equally well by one cut, that is, by two pieces of normal speed fitted to the same points; its score is then multiplied by 0.6. Candidates shorter than 0.8 s need three times the minimum weight.

### 4.4 Chaining, bridging and word-guided boundaries

The candidates overlap and contradict each other; the kept segments are the subset that covers B best. Sorted by their end on the B axis, the candidates are chained by dynamic programming,

$$G(k) = \sigma_k - c_{\mathrm{seg}} + \max\Big(0,\; \max_{m \prec k} \big[G(m) - \omega_{mk} \min(\eta_m, \eta_k)\big]\Big), \tag{5}$$

where $\sigma_k$ is the score of candidate $k$, $\eta_k$ its score per second, $c_{\mathrm{seg}} = 1.5$ a cost per segment that discourages fragmentation, $m \prec k$ ranges over the candidates that start and end earlier than $k$, and $\omega_{mk}$ is the length by which $m$ and $k$ overlap on the B axis, allowed up to half of the shorter one or 6 s. An overlap is charged at the lower score density because one of the two segments will lose that part; without it, two long segments that both reach into a short sped-up piece between them could never be chained. The best chain ends at $\arg\max_k G(k)$.

The chosen segments are then repaired. Consecutive segments on the same line ($|o_k - o_{k+1}| \le 0.12$ s, same speed) are bridged if the gap between them is short, or if the frames in the gap still match their mapped frames of A with median similarity of at least 0.8, or if a reframed crop of A reproduces them (Section 5.1), in each case provided that the recognized words in the gap, if there are at least four, are found at their mapped times in A for at least 30% of them. A gap that fails these tests stays open and becomes a replacement; the word test is what separates a replaced passage of a lecture from a kept one, since two classrooms look alike at thumbnail size. Segment ends are extended frame by frame while the similarity stays above 0.85, again unless the words of the added stretch disagree. Pieces of A that are too short to form candidates, such as the second of lead-in before an insertion, are recovered by testing the offsets that align an uncovered part of B with an uncovered part of A at either end, and the offsets of the neighbouring segments, by frame similarity or by the reframing check. Finally, the cut between two adjacent segments $L$ and $R$ is placed where pictures and words agree best,

$$t^\ast = \arg\max_{t} \Big[\sum_{t_B < t} v_L(t_B) + \sum_{t_B \ge t} v_R(t_B) + \lambda \sum_{w:\, t_w < t} m_L(w) + \lambda \sum_{w:\, t_w \ge t} m_R(w)\Big], \tag{6}$$

where $v_L(t_B)$ is the thumbnail similarity of the B frame at $t_B$ to its image under the mapping of $L$, $m_L(w) \in \{0,1\}$ indicates whether the recognized character $w$ of B finds the same pinyin within 0.15 s of its image in A under $L$, $\lambda = 1$, and $t$ ranges over a window of $\pm 3$ s. In moving pictures the frame term decides; in a static shot it is flat and the words decide, which is what places a cut of one or two characters. In a silent static stretch both terms are flat, and among cuts within 0.3 of the best score the one that leaves no part of A unexplained and explains no part twice is preferred.

### 4.5 Reading the operations

With the kept segments fixed, the uncovered parts of B longer than 0.15 s are insertions, and the uncovered parts of A are cuts, or trims at the ends of A; at the ends, where the frame grid leaves slivers, at least 0.35 s is required. An insertion and a cut that lie between the same two segments on both axes, within 1.2 s, form a replacement. Moves are the segments outside a duration-weighted longest increasing subsequence of the A start times taken in B order; when a segment was moved past a longer one, this reports the shorter of the two as moved, which is the usual reading. Segments with $s_k \neq 1$ are speed changes. Algorithm 1 summarizes the stage and Listing 1 shows its core.

```
Algorithm 1. Joint alignment of two versions
Input:  frame hashes h, thumbnails z of A and B; recognized scripts of A and B
Output: kept segments (s_k, o_k, beta0_k, beta1_k); timeline operations
1:  P <- frame seeds with weights w_ij, distinctive if |N_j| <= 4        Eq. (3)
2:  P <- P + script anchors of shared pinyin trigrams, archive-weighted  Eq. (4)
3:  for each speed s in S: vote o = t_B - s t_A (all and distinctive points)
4:      split each line into runs at gaps > 2.5 s -> candidates (s, o, ends, score)
5:  K <- best chain of candidates over the B axis, overlaps charged     Eq. (5)
6:  bridge same-line neighbours if frames (or a reframed crop) and words agree
7:  extend ends while frames match and words agree; fill short pieces of A
8:  place each cut between adjacent segments by frames and words        Eq. (6)
9:  uncovered B -> INS; uncovered A -> DEL or TRIM; same-slot pairs -> REP
10: segments outside the weighted LIS of A order -> MOV; s_k != 1 -> SPD
```

**Listing 1.** Offset voting and chaining of candidate segments (NumPy), simplified: the rule that candidates shorter than 0.8 s need three times the minimum weight and the one-cut test of Section 4.3 are left out.

```python
import numpy as np

SPEEDS = (1.0, 0.8, 2 / 3, 0.5, 4 / 3)                  # t_B = s * t_A + o


def wmedian(x, w):
    i = np.argsort(x)
    c = np.cumsum(w[i])
    return x[i][np.searchsorted(c, c[-1] / 2)]


def candidates(pts, bin_s=0.1, tol=0.15, gap=2.5, min_w=2.0):
    """pts: rows (t_A, t_B, weight, distinctive). Returns runs (s, o, b0, b1, score)."""
    tA, tB, w, strong = pts.T
    strong = strong > 0
    out = []
    for s in SPEEDS:
        o = tB - s * tA
        lo = o.min() - 2 * bin_s
        idx = ((o - lo) / bin_s).astype(int)
        peaks = set()
        for m in (np.ones(len(w), bool), strong):        # all seeds, distinctive seeds
            h = np.bincount(idx[m], w[m], idx.max() + 3)
            h = np.convolve(h, np.ones(3), "same")
            top = (h >= min_w) & (h >= np.roll(h, 1)) & (h > np.roll(h, -1))
            peaks |= set(np.nonzero(top)[0].tolist())
        for k in sorted(peaks):
            sel = np.abs(o - (lo + (k + 0.5) * bin_s)) <= tol
            ref = sel & strong if (sel & strong).sum() >= 3 else sel
            oc = wmedian(o[ref], w[ref])
            sel = np.abs(o - oc) <= tol
            ta = np.sort(tA[sel & strong])                # extent: distinctive seeds
            for t in np.split(ta, np.nonzero(np.diff(ta) > gap)[0] + 1):
                if len(t) == 0:
                    continue
                score = w[sel & (tA >= t[0]) & (tA <= t[-1])].sum()
                if s != 1.0:                              # speed changes need more
                    score *= 0.6
                    ok = t[-1] - t[0] >= 3.0 and len(t) >= 15
                else:
                    ok = t[-1] - t[0] >= 0.2
                if ok and score >= min_w:
                    b0, b1 = s * t[0] + oc - 0.05, s * t[-1] + oc + 0.05
                    out.append((s, oc, b0, b1, score))
    return out


def chain(cands, seg_cost=1.5, max_frac=0.5, max_ov=6.0):
    """Best chain over the B axis, Eq. (5); overlaps cost the lower score density."""
    cands = sorted(cands, key=lambda c: (c[3], c[2]))
    dens = [c[4] / max(c[3] - c[2], 0.1) for c in cands]
    G, back = [], []
    for k, c in enumerate(cands):
        best, arg = 0.0, -1
        for m in range(k):
            d = cands[m]
            if d[3] >= c[3] or d[2] >= c[2]:
                continue
            ov = max(0.0, d[3] - c[2])
            if ov > min(max_frac * min(d[3] - d[2], c[3] - c[2]), max_ov):
                continue
            val = G[m] - ov * min(dens[m], dens[k])
            if val > best:
                best, arg = val, m
        G.append(c[4] - seg_cost + best)
        back.append(arg)
    k = int(np.argmax(G)) if G else -1
    keep = []
    while k >= 0:
        keep.append(cands[k])
        k = back[k]
    return keep[::-1]
```

## 5. Localizing modifications and confirming script changes

### 5.1 Picture changes

For an analysis frame $b$ of B at time $t_B$ in segment $k$, the native frames of A around $t_A = (t_B - o_k)/s_k$ are compared on 40x22 normalized thumbnails and the best one, $a_i$, is taken as its counterpart. A colour model then maps A onto B,

$$b(x) \approx M^\top \begin{bmatrix} a_i(x) \\ 1 \end{bmatrix}, \qquad M \in \mathbb{R}^{4 \times 3}, \tag{7}$$

fitted by three rounds of least squares with Cauchy weights $1/(1 + (e/\gamma)^2)$, where $e$ is the residual of a pixel and $\gamma = \max(2, 1.5\,\operatorname{med} e)$. Grading, level shifts, saturation changes and tints are all affine in RGB, so the model absorbs them, while a sticker or a blurred face, which covers a small part of the frame, receives low weight and stays in the residual. The residual tolerates one frame of timing error and one pixel of misregistration,

$$r(x) = \min_{i' \in \{i-1, i, i+1\}} \; \min_{d \in \{-1,0,1\}^2} \tfrac{1}{3} \Big\lVert b(x) - M^\top \begin{bmatrix} a_{i'}(x+d) \\ 1 \end{bmatrix} \Big\rVert_1, \tag{8}$$

which keeps a talking mouth or a slightly rescaled edge from being taken for an edit.

How large a residual coding noise produces depends on the content: it is small on flat areas and large at edges and in texture, the same dependence that just-noticeable-difference models describe for the eye [19]. Let $g(x)$ be the Sobel gradient magnitude of the colour-mapped A frame, maximized over a 3x3 neighbourhood. Over all analysed frames of the pair, the median residual in twenty quantile bins of $g$ is fitted by a line, and the residual is normalized by it,

$$\operatorname{med}[\,r \mid g\,] \approx c + \kappa\, g, \qquad \zeta(x) = \frac{r(x)}{c + \kappa\, g(x)}. \tag{9}$$

Because the line is fitted to the pair itself, the threshold adapts to the bit rates, the scaling and the number of encodings that the two versions went through. Fig. 2(a) shows the fitted lines of four unedited reported pairs whose B was encoded differently. The normalized residual is averaged over 3x3 pixels and thresholded at $\tau = 4$; the mask is opened, pixels within two pixels of each other are grouped (so that the characters of one caption form one region), and regions of at least eight pixels are kept. Regions are linked over consecutive analysis frames when their boxes overlap with an intersection over union of at least 0.15, with one missing frame allowed; tubes that overlap in time by half and touch in space are merged, and tubes shorter than 0.3 s are dropped.

Each tube is described by 19 features: its duration, mean box and area, the motion of its centre, the mean and maximum of $\zeta$, and the changes it makes in the box, namely the log ratio of Laplacian energy (a Gaussian blur lowers it, a caption raises it, a mosaic can do either), the contrast ratio, the change of saturation and of mean colour, the fill ratio of the box, and flags for the subtitle band and the frame border. A random forest of 300 trees with balanced class weights assigns each tube to OVL, SUB, BLUR or REM, or to NOISE, in which case the tube is dropped. The forest is trained once on the tubes of the development replays (Section 6.2), labelled by the edits they overlap; it needs no labelled pairs of the material under review. Fig. 2(b) shows two of the features for the tubes of the development replays: coding noise forms a dense cluster of weak tubes, stickers and captions stand out by a strong residual and added detail, removals lose detail, and the faint tubes of subtitle corrections and blurs lie at the edge of the noise cluster, which is where the forest errs (Section 7.2).

![](figures/fig2_noise.png){width=85%}

Figure 2. (a) Coding-noise model of Eq. (9) for four unedited reported pairs: median residual in twenty quantile bins of the gradient of A (dots) and the fitted line, for B encoded once at three quality levels and twice. (b) Change tubes of the development replays by their mean normalized residual and the log ratio of Laplacian energy in their box, coloured by the edit they overlap; the forest uses these and seventeen further features.

Two kinds of change cover the whole frame. For colour grading, the colour models of all analysed frames are compared with their element-wise median $\bar M$, which represents the transcoding of the pair, on 256 pixels of the frame's own colours: frames with $\operatorname{mean}_x |[a(x)^\top\, 1](M_f - \bar M)| \ge 9$ for at least 0.8 s form a COL item, and when $\bar M$ itself deviates from the identity by as much, the whole video is reported as graded. For reframing, frames in which more than 35% of the pixels exceed $\tau$ are searched for a crop of A that reproduces them, at scales 1.08 to 1.40 in steps of 0.04 and 9x9 positions, by normalized correlation at 80x45 pixels; a correlation of at least 0.80 on at least half of the frames gives a ZOOM item with the scale, and otherwise the frames are reported as an unexplained change.

### 5.2 Audio changes

The soundtracks are compared as log-mel spectra with 40 bands between 60 and 7,600 Hz, 25 ms windows and a hop of 10 ms; the logarithm has a floor of $10^{-4}$ of the mean band power, so that the coding noise of near-silent frames does not dominate. For a segment of normal speed, without its first and last 0.3 s, where an imprecise cut would leak the neighbouring audio, the lag between the soundtracks is searched within $\pm 100$ ms by correlating frame energies, the gain $\hat\mu$ is the median log-energy difference over loud frames, and the frame distance is

$$d(n) = \frac{1}{40} \sum_{m=1}^{40} \big| L_B(n, m) - L_A(n', m) - \hat\mu \big|, \tag{10}$$

smoothed over 100 ms, where $n'$ is the frame of A mapped from frame $n$ of B. The distance is normalized by its own median and median absolute deviation over all kept frames of the pair, $\zeta_a = (d - \operatorname{med} d)/(1.4826\,\operatorname{MAD}\, d)$, so that coding differences set the scale. Frames with $\zeta_a > 4.5$ whose excess $d - \operatorname{med} d$ also exceeds 0.5 in natural-log power (about 2 dB averaged over the bands) form audio changes when they last at least 0.3 s, merged across gaps of 0.3 s; the absolute floor removes the short blips that low-bit-rate coding leaves at transients, which the relative scale alone lets through on very clean pairs. Replaced background music is quieter and longer: a second detector averages the excess, clipped at 1, over 2 s and reports stretches above 0.3 that last at least 2.5 s. When the median distance of the whole pair exceeds 0.45, the soundtrack as a whole is reported as different; on the unedited development copies the median stayed at or below 0.36, while the 5 development pairs whose entire score had been replaced lay between 0.52 and 0.94.

An audio change whose level falls by more than 2.5 in natural-log power (about 11 dB), or whose energy is concentrated in one band, is a mute or a bleep. Replaced music is audible mainly in the pauses of the narration, where it is not ducked: a change that lies at least 15% in pauses of A and is there at least half as strong as during speech is typed as music, a change of at most 8 s that the recognized speech of A covers by half as re-voicing, and the remainder as music.

### 5.3 Audio-confirmed script comparison

Within each kept segment, the recognized characters of A inside its A interval and those of B inside its B interval are compared as sequences of toneless pinyin keys. A sequence matcher finds the longest matching blocks, so that a homophone confusion of the recognizer disappears at once, and each remaining run of differences, with characters $x_1 \ldots x_p$ in A and $y_1 \ldots y_q$ in B, receives a phonetic edit cost $C$ by Needleman-Wunsch alignment with

$$c_{\mathrm{sub}}(x, y) = \begin{cases} 0.2 & \text{same toneless pinyin} \\ 0.6 & \text{same initial or same final} \\ 1 & \text{otherwise} \end{cases}, \qquad c_{\mathrm{ins}} = c_{\mathrm{del}} = \begin{cases} 0.5 & \text{function character} \\ 1 & \text{otherwise.} \end{cases} \tag{11}$$

The function characters are 的, 了, 吗, 呢, 吧, 啊, 呀, 嘛, 着, 过, 就, 都, 也, 还, 又, 很, 是, 在 and 和, which recognizers often drop or add. Recognition errors are mostly single characters, so their cost is small, but a single re-dubbed character, for example 不 replaced by 将, costs as much as one recognition error. The decisive observation is that identical audio cannot change the words: if the soundtrack of a span is unchanged, a difference between the two transcripts of that span comes from the recognizer. A run is therefore accepted as a script change when

$$C \ge \theta_{\mathrm{hi}} \quad \text{or} \quad \big(C \ge \theta_{\mathrm{lo}} \;\text{and an audio change of Section 5.2 lies within 0.15 s of the run}\big), \tag{12}$$

with $\theta_{\mathrm{hi}} = 2.5$ and $\theta_{\mathrm{lo}} = 0.9$. A long rewording is accepted on its own; a changed digit or negation is accepted when the audio confirms it, unless the new character keeps the initial or the final of the old one (不 replaced by 需, 四 by 三), which costs only 0.6 and is dismissed even then (Section 8). Listing 2 shows this check.

**Listing 2.** Pinyin-aware script comparison with audio confirmation (Python).

```python
import difflib
from pypinyin import Style, lazy_pinyin

# function characters (Section 5.3), one per line, UTF-8
FUNC = set(open("function_chars.txt", encoding="utf-8").read().split())


def key(ch, style=Style.NORMAL):
    return lazy_pinyin(ch, style=style, strict=False)[0]


def sub_cost(a, b):
    if a == b:
        return 0.0
    if key(a) == key(b):
        return 0.2                                       # homophone
    same_initial = key(a, Style.INITIALS) == key(b, Style.INITIALS) != ""
    if same_initial or key(a, Style.FINALS) == key(b, Style.FINALS):
        return 0.6
    return 1.0


def indel(c):
    return 0.5 if c in FUNC else 1.0


def run_cost(xs, ys):
    """Needleman-Wunsch cost of one run of differences, Eq. (11)."""
    prev = [0.0]
    for y in ys:
        prev.append(prev[-1] + indel(y))
    for x in xs:
        row = [prev[0] + indel(x)]
        for j, y in enumerate(ys):
            row.append(min(prev[j + 1] + indel(x), row[j] + indel(y),
                           prev[j] + sub_cost(x, y)))
        prev = row
    return prev[-1]


def script_changes(rec_a, rec_b, audio_runs, to_b, hi=2.5, lo=0.9, pad=0.15):
    """rec_*: recognized (char, t0, t1) of one kept segment; to_b maps A time to B
    time; audio_runs: spans (t0, t1) of audio change in B."""
    ka, kb = [key(c) for c, _, _ in rec_a], [key(c) for c, _, _ in rec_b]
    out = []
    sm = difflib.SequenceMatcher(None, ka, kb, autojunk=False)
    for tag, i1, i2, j1, j2 in sm.get_opcodes():
        if tag == "equal":
            continue
        old = "".join(c for c, _, _ in rec_a[i1:i2])
        new = "".join(c for c, _, _ in rec_b[j1:j2])
        if j2 > j1:                                  # words heard in B
            t0, t1 = rec_b[j1][1], rec_b[j2 - 1][2]
        else:                                        # words gone: where they were
            t0, t1 = to_b(rec_a[i1][1]), to_b(rec_a[i2 - 1][2])
        heard = any(a - pad < t1 and t0 < b + pad for a, b in audio_runs)
        cost = run_cost(old, new)
        if cost >= hi or (cost >= lo and heard):
            out.append((old, new, t0, t1, cost, heard))
    return out
```

### 5.4 Fusion and the report

The items of the three channels are merged into the report. Each accepted script change that an audio change confirms becomes a re-dubbing item with the old and new words and the time span of those words, or a mute when the audio level dropped and no new words were heard; the audio change itself is reported separately only when it extends more than a second beyond the words, as when the music was also replaced. Audio changes without a script change are typed as described in Section 5.2. A script change without an audio change, which can only be accepted by its high cost, is reported as a re-dubbing marked unconfirmed. Timeline operations carry the words of the material they cut or insert, so that B can read the report as a script with tracked changes as well as a list of time codes (Section 7.7).

## 6. Implementation and experimental setup

### 6.1 Implementation

The method was implemented in Python with NumPy, SciPy and scikit-learn; ffmpeg decodes both versions to the analysis streams, and pypinyin converts characters to pinyin. In operation, the scripts come from the subtitle files of the editing project or from FunASR's Paraformer with character timestamps [12, 23]. The whole method runs on one CPU core per pair of videos, so that a desktop computer of a media centre can process several pairs at once; Section 7.6 reports its speed. All thresholds were set on the development replays described next and were not changed for the reported ones.

### 6.2 Calibrated replays

Public datasets of edited videos annotate the segments two videos share [4, 5], not the full list of edits between two versions, and the material of a media centre cannot be released. The evaluation therefore replays edit projects whose ground truth is known by construction. Each project is an original video of one of four genres:

- **News:** an anchor in a studio with a headline bar, and street scenes with passers-by, vehicles and shop signs.
- **Lectures:** a teacher beside slides that change with the narration.
- **Government notices:** cards with dates, times, addresses and telephone numbers.
- **Agricultural promotions:** a host, products with price tags, fields and markets, all in fast cuts.

The pictures are rendered procedurally at 640x360 pixels and 25 frames per second, with camera pans, slow zooms, sensor noise, station logos and, in 89% of the reported originals, burned-in subtitles. The narration follows scripts drawn from about twenty templates per genre, whose slots hold the numbers, dates, prices, names and negations that editors typically change. It is synthesized syllable by syllable at about four to five characters per second, the usual pace of Mandarin narration, with a pitch contour from the Mandarin tone, formants from the final and a burst or noise onset from the initial. The resulting signal has the rhythm, pauses and spectral variety of speech but no lexical content. Background music, ducked under the narration, and ambience complete the soundtrack.

Because the synthetic narration cannot be recognized, the transcripts come from a recognition channel calibrated to a Mandarin recognizer. On the originals its character error rate is 6.8%, matching the 6.74% of Paraformer on WenetSpeech test_net [13], and 55% of its errors are homophone substitutions, in line with the ChineseHP error rates [26]; the rest are other substitutions, deletions and insertions, with function characters 1.5 times as error-prone. Timestamps jitter by up to 30 ms, less than the 71 ms average shift reported for FunASR [12]. Characters whose audio an edit altered (cut through at a clip boundary, sped up, or within 0.3 s of a mute or re-dub) are recognized with twice the error rate and independently of A. Recognition of identical audio is deterministic, so a character whose audio is unchanged in B repeats A's outcome with probability $\rho = 0.8$; the other 20% stand for a different context and a different coding of the soundtrack.

Each original has four edited versions and one copy without edits. An edited version receives one to three timeline operations, up to three picture edits and up to two audio edits, drawn with genre-specific frequencies from the catalogue of Table 1; when a re-dubbed sentence carries a burned-in subtitle, the subtitle is corrected as well in 60% of the cases, which can add a fourth picture edit. Every version, including the unedited copy, then passes through the nuisance transformations of a platform or an editing tool:

- re-encoding with H.264 at CRF 23 to 33, against 18 to 23 for the originals, and twice in half of the versions;
- a picture size of 640x360, 480x270 or 854x480;
- a frame rate of 25, 30 or 24;
- per-channel gain changes of up to 3% and offsets of up to 3 grey levels;
- AAC audio at 48 to 96 kbit/s with a sample rate of 16 or 44.1 kHz and a gain change of up to 3 dB.

The development replays (seed 100) contain 24 originals and 120 pairs. They were used for every design decision and for training the typing forest. The reported replays (seeds 101 to 105) contain five independent draws of 16 originals each, four per genre, giving 400 pairs: 320 edited versions with 1,428 edits and 80 unedited copies. Table 2 summarizes them.

Table 2. Reported replays (seeds 101 to 105) by genre: originals, their mean length, pairs (each original with four edited versions and one unedited copy) and true edits by family.

| Genre | Originals | Mean length (s) | Pairs | Edited | Timeline edits | Picture edits | Audio edits | With subtitles |
|---------|------|------|------|------|------|------|------|------|
| News | 20 | 67.2 | 100 | 80 | 151 | 112 | 73 | 80% |
| Lecture | 20 | 67.8 | 100 | 80 | 150 | 122 | 91 | 95% |
| Notice | 20 | 57.4 | 100 | 80 | 153 | 137 | 84 | 90% |
| Promotion | 20 | 52.7 | 100 | 80 | 150 | 136 | 69 | 90% |
| All | 80 | 61.3 | 400 | 320 | 604 | 507 | 317 | 89% |

### 6.3 Baselines

Five baselines represent the tools a reviewer could use today. **Sync-diff** finds one global offset by correlating the thumbnails and compares the frames at that offset with SSIM [18], as file-compare functions of quality-control tools do; runs of at least 0.3 s below a threshold are reported as changes. **DTW-diff** aligns the thumbnail sequences by dynamic time warping with a step penalty; runs of insertion steps and deletion steps are reported as insertions and cuts, and diagonal runs whose cost exceeds a threshold as changes. **VCL** is copy segment localization by temporal Hough voting and chaining [5, 8], implemented with the voting and chaining of Section 4 on frame seeds alone and without verification; it reports the timeline operations. **Text-diff** compares the recognized scripts of the two versions character by character with a sequence matcher and reports replaced, deleted and inserted text with its time codes. **DTW+text** joins the outputs of DTW-diff and Text-diff. The thresholds of Sync-diff and DTW-diff were chosen on the development replays for the best edit-level F1, on a coarse grid over SSIM thresholds from 0.6 to 0.99 and DTW cost thresholds from 0.0002 to 0.6 with step penalties from 0.05 to 2.5, refined around the best values; both optima lay inside the grids (SSIM 0.97; DTW step penalty 1.50 and cost 0.001). All baselines are the authors' implementations of the published ideas, and the transcript differences of Text-diff are placed on both axes in a way comparable to the proposed method: a removed passage is located in B at the pause between the neighbouring recognized characters.

### 6.4 Metrics

The report and the ground truth are compared at three levels.

- **Edits.** A true edit is found when reported items cover at least half of its interval, both padded by 0.25 s. The interval lies on the A axis for cuts and trims and on the B axis otherwise. A reported item is correct when at least half of it lies on true edits. Precision, recall and F1 follow, and the typed variants also require the same type.
- **Words.** Every narration character of A that is missing from B, and every character of B that is new, is a changed word. A word counts as flagged when the report's spans of cut, inserted, replaced, re-dubbed or muted words cover at least half of it.
- **Practical cost.** Two measures describe the cost for B: the number of items reported on an unedited copy, and the review excess, which is the fraction of B covered by the report minus the fraction truly changed.

Three choices make the edit-level scores lenient, for all methods alike. Precision is computed on the edited versions, while the items on unedited copies are counted separately; an item that lies under a whole-video edit, such as a sticker shown throughout, counts as correct; and a trim reported as a cut counts as correctly typed. Section 7.1 also reports a strict precision without the first two, which ignores whole-video edits altogether.

For local picture edits the localization is the intersection over union of the reported and true boxes, averaged over the frames of the edit. For timeline operations the boundary error is the larger of the start and end errors. Results are pooled over the five reported draws, and the spread between draws is given as a standard deviation.

## 7. Results

### 7.1 Overall comparison

Table 3 compares the methods on the 400 reported pairs. The proposed method found 92% of the 1,428 true edits (recall 0.92) with a precision of 0.90 and an F1 of 0.91; over the five draws its F1 varied between 0.88 and 0.93. The best baselines reached an F1 of 0.72 (DTW+text) and 0.69 (DTW-diff); copy localization alone (VCL) reached 0.51, and the two single-channel comparisons, Sync-diff and Text-diff, 0.47 and 0.52. The baselines fail in characteristic ways. Sync-diff loses the timeline at the first cut and flags everything after it, which gives it recall at the cost of precision. DTW-diff follows cuts and insertions but cannot express a move or a speed change and misses changes inside frames that DTW pairs well. VCL reports only what is not shared. Text-diff sees only words and, like DTW+text, reports every recognition difference: on the unedited copies these two produced 5.45 and 5.70 items per copy. The proposed method reported 0.75 items per unedited copy and left 78% of them without any item; the picture-only baselines reported fewer (Sync-diff 0.36, DTW-diff 0.25, VCL 0.05), but they also found far fewer edits. Under the strict precision of Section 6.4, which counts the items on unedited copies and ignores whole-video edits altogether, so that even the items reporting such an edit earn no credit (39 of the 320 edited versions carry one), the proposed method reached 0.83, against 0.64 for DTW-diff, 0.53 for DTW+text and 0.46 for Text-diff.

Finding an edit is not yet describing it. With the right type required, the proposed method reached an F1 of 0.64, against at most 0.25 for the baselines. On the changed words, it flagged the words that were cut, inserted, re-dubbed or muted with an F1 of 0.836 (precision 0.820, recall 0.853); Text-diff flagged almost all of them as well (recall 0.93), but with a precision of only 0.52, because about half of what it flags is recognition noise. The review excess of the proposed report was close to zero (-0.01): the report covered about as much of B as had truly changed, so B can review the flagged stretches instead of the whole video. Timeline operations were placed with a median boundary error of 0.09 s. The 90th percentile, 1.71 s, comes mostly from insertions and replacements (44 of the 62 timeline edits whose boundaries were more than 1 s off), whose new material was partly aligned to A, as discussed in Section 7.2.

Table 3. Main comparison on the 400 reported pairs. P, R and F1 at the edit level (any type), typed F1, F1 on changed words, items reported per unedited copy, and the review excess (fraction of B covered by the report minus the fraction truly changed, edited pairs). F1 values are pooled; the standard deviation over the five draws is given after the edit-level F1.

| Method | P | R | F1 (sd) | Typed F1 | Word F1 | Items per unedited copy | Review excess |
|------------|------|------|-----------|------|------|------|------|
| Proposed | 0.90 | 0.92 | 0.91 (0.02) | 0.64 | 0.84 | 0.75 | -0.01 |
| Sync-diff | 0.39 | 0.59 | 0.47 (0.04) | -- | 0.00 | 0.36 | 0.18 |
| DTW-diff | 0.70 | 0.67 | 0.69 (0.04) | 0.21 | 0.45 | 0.25 | -0.07 |
| VCL | 0.58 | 0.46 | 0.51 (0.03) | 0.15 | 0.21 | 0.05 | -0.07 |
| Text-diff | 0.60 | 0.46 | 0.52 (0.01) | 0.21 | 0.67 | 5.45 | -0.29 |
| DTW+text | 0.64 | 0.80 | 0.72 (0.03) | 0.25 | 0.64 | 5.70 | -0.04 |

### 7.2 Results by edit type and genre

Table 4 and Fig. 3 break the results down by type. Timeline operations were found almost completely (99% of them) and typed in 76% of the cases; cuts, trims and moves were typed best. Replacements were typed correctly in only 33% of the cases, and insertions in 58%. The main cause was not the timeline but the material: an insertion or replacement taken from another video of the same series shares set phrases and, in lectures and notices, the same layout with A, so part of it was aligned to A and reported as a re-dubbed and re-scored passage of a kept segment instead. The passage was still flagged, but under the wrong name. Speed changes were found in 98% of the cases, against 30% for DTW-diff and 33% for VCL; DTW+text reached 67% mainly through its transcript part, and Sync-diff covered 81% by flagging whole stretches.

Table 4. Recall by edit type on the reported pairs: share of the true edits found (any type) and found with the right type by the proposed method, and found by the baselines.

| Type | n | Proposed found | Proposed typed | DTW+text | VCL | Text-diff | Sync-diff |
|------|-----|------|------|------|------|------|------|
| DEL | 224 | 100% | 85% | 100% | 51% | 100% | 0% |
| TRIM | 94 | 100% | 96% | 93% | 69% | 3% | 0% |
| INS | 92 | 100% | 58% | 100% | 75% | 71% | 100% |
| REP | 69 | 100% | 33% | 100% | 77% | 96% | 100% |
| MOV | 61 | 97% | 95% | 100% | 84% | 93% | 100% |
| SPD | 64 | 98% | 73% | 67% | 33% | 47% | 81% |
| OVL | 154 | 100% | 99% | 82% | 35% | 4% | 74% |
| SUB | 117 | 62% | 52% | 31% | 25% | 4% | 68% |
| BLUR | 52 | 33% | 17% | 52% | 29% | 8% | 71% |
| REM | 36 | 86% | 67% | 81% | 50% | 0% | 75% |
| COL | 95 | 99% | 95% | 77% | 31% | 4% | 77% |
| ZOOM | 53 | 98% | 92% | 100% | 72% | 4% | 100% |
| DUB | 129 | 95% | 89% | 99% | 30% | 98% | 58% |
| VOICE | 54 | 91% | 61% | 50% | 26% | 26% | 54% |
| MUTE | 57 | 98% | 86% | 91% | 28% | 88% | 61% |
| MUS | 77 | 78% | 69% | 27% | 35% | 4% | 60% |

![](figures/fig3_types.png){width=88%}

Figure 3. Share of the true edits of each type found by the proposed method and three baselines on the reported replays; the black mark shows the share found with the right type by the proposed method.

Among picture edits, stickers and logos (100%), colour grading (99%) and reframing (98%) were found almost without exception, and removed objects in 86% of the cases. Corrected subtitles (62%) and blurs (33%) were the weakest types: a corrected character or a blurred face, plate or sign changes a small region whose texture is often low already, and the typing forest, which had only 19 subtitle tubes and 11 blur tubes of the development replays to learn from, rejected many of these faint tubes as coding noise (Section 7.4). A re-dubbed sentence whose subtitle was corrected as well was then reported through its words only. Sync-diff's recall on these types (71% for blurs) comes from flagging whole stretches after a cut, and DTW+text marks the frames of 52% of the blurs as changed, but neither locates the changed region in the frame. Where a local picture edit was found, the detected tube matched its true box with a mean intersection over union of 0.53, and in 69% of the 274 found edits with at least 0.5 (Fig. 4).

![](figures/fig4_examples.png){width=92%}

Figure 4. Local picture edits found in the reported replays. Each column shows a frame of A (top) and the matching frame of B (bottom) with the true region (dashed) and the detected change tube (solid). The examples are the first reported pairs whose edit of the given type was found, typed correctly and localized with an intersection over union of at least 0.5.

Audio and script edits were found in 91% of the cases: re-dubbed words in 95%, muted words in 98%, re-voiced sentences in 91% and replaced music in 78%. The picture-only baselines can find them only by flagging whole stretches, as Sync-diff does after the first cut. Text-diff found re-dubbed words (98%) and mutes (88%), whose words disappear from the transcript of B, but few re-voicings (26%), which it noticed only where the new voice changed the recognition errors, and hardly any replaced music (4%). The proposed method typed re-voicing correctly in only 61% of the cases, often as music, because the rule that separates the two looks at the pauses of the narration, and a re-voiced sentence followed by a pause looks like music.

By genre, the proposed method found 95% of the edits in notices, 92% in lectures, 90% in promotions and 89% in news; the news videos contain nearly half of the blurred faces, plates and signs (25 of 52).

### 7.3 What the script adds

Fig. 5 shows why the words matter for the alignment. In a news video with moving pictures (a), the frame seeds alone lie densely on the lines of the kept segments, and the script anchors only confirm them. In a lecture (b), the frames of the static shot match dozens of frames of A equally well and give no seeds at all; the script anchors on both sides of a cut of 2 characters (十八, 0.48 s) form two parallel rows 0.48 s apart, and the cut is placed between them by Eq. (6).

![](figures/fig5_alignment.png){width=85%}

Figure 5. Seeds and kept segments of two reported pairs. Grey dots are frame seeds (size by weight), orange dots script anchors, navy lines the kept segments found, red dashed lines the true mapping and shaded bands inserted material. (b) shows the offsets $t_B - t_A$ in a 12 s window around a cut of 2 characters in a static lecture shot, where the frames give no seeds.

Fig. 6 shows the script check at work on a re-dubbed number in a government notice, where 二十二天 (twenty-two days) became 二十三天 (twenty-three days). The recognized scripts differ in several places. A homophone confusion disappears when the scripts are compared on pinyin; small differences in spans where the audio is unchanged are dismissed as recognition noise; and only the re-dubbed words, where the audio distance rises above its threshold, are accepted, with the old and the new words.

![](figures/fig6_script.png){width=85%}

Figure 6. Script check on a re-dubbed passage. Top: recognized characters of A and B (teal, homophone confusions matched on pinyin; grey boxes, differences dismissed as recognition noise; red boxes, accepted changes with their phonetic cost C). Bottom: normalized audio distance with the threshold of Section 5.2.

### 7.4 Ablation

Table 5 removes or replaces one component at a time on the 160 pairs of seeds 101 and 102.

Table 5. Ablation on the 160 pairs of seeds 101 and 102: edit-level F1, typed F1, F1 of the timeline, picture and audio families (typed), F1 on changed words, and items per unedited copy.

| Variant | F1 | Typed F1 | Timeline | Picture | Audio | Word F1 | Unedited copies |
|----------------------------|------|------|------|------|------|------|---------|
| Full method | 0.92 | 0.66 | 0.75 | 0.77 | 0.49 | 0.85 | 0.41 |
| without script anchors (frames only) | 0.84 | 0.37 | 0.33 | 0.51 | 0.30 | 0.30 | 0.53 |
| without frame seeds (script only) | 0.92 | 0.65 | 0.74 | 0.77 | 0.50 | 0.86 | 0.41 |
| characters instead of pinyin | 0.92 | 0.60 | 0.72 | 0.76 | 0.42 | 0.82 | 0.41 |
| without audio confirmation | 0.87 | 0.58 | 0.75 | 0.77 | 0.37 | 0.82 | 1.69 |
| without script comparison | 0.91 | 0.64 | 0.75 | 0.77 | 0.38 | 0.78 | 0.41 |
| without audio comparison | 0.86 | 0.64 | 0.75 | 0.77 | 0.08 | 0.83 | 0.03 |
| fixed threshold (tuned) instead of noise model | 0.91 | 0.64 | 0.75 | 0.72 | 0.49 | 0.85 | 0.41 |
| without colour model | 0.89 | 0.59 | 0.75 | 0.54 | 0.49 | 0.85 | 0.38 |
| rules instead of the typing forest | 0.77 | 0.36 | 0.75 | 0.20 | 0.49 | 0.85 | 12.91 |

For the timeline and for the words, the script anchors were the most important component. With frames alone, the alignment lost its way through static shots: the timeline F1 fell from 0.75 to 0.33, most in lectures (from 0.77 to 0.00) and least in notices (from 0.61 to 0.33), the 90th percentile of the boundary error rose from 1.69 s to 14.64 s, and the misaligned stretches produced spurious audio and script differences, so that the F1 on changed words collapsed from 0.85 to 0.30 (review excess 0.25). The reverse experiment, script anchors without frame seeds, changed little (F1 0.920 against 0.916): almost every stretch of the replays carries narration, and frames still enter bridging, extension and cut placement.

Without the audio comparison, the audio-only edits were lost (recall 0.78), and re-dubbed words were found only when their phonetic cost alone was high enough (47%). Without the audio confirmation, recognition noise came back: 1.69 items per unedited copy instead of 0.41, and a precision of 0.83. Without the script comparison, re-dubbed passages were still found through their audio but their words were not (recall on changed words 0.67 instead of 0.87). Comparing characters instead of pinyin, which also drops the archive weighting of Eq. (4) and the reduced cost of function characters, turned homophone confusions next to real audio changes into extra re-dubbing items; several fell on the same true edit, so the edit-level F1 even rose slightly (0.923 against 0.916), but the precision on changed words fell from 0.84 to 0.76 and the typed F1 from 0.66 to 0.60.

In the picture channel, the gain of the noise model was modest. A fixed threshold of 6 grey levels on the residual, the best of five levels tried on the development replays, came close: the picture F1 was 0.72 against 0.77, with fewer subtitle corrections found (53% against 65%) but more blurs (43% against 33%), and found tubes were localized as well as before (0.57). A fixed level has to be tuned, however: an untuned 22 grey levels found only 15% of the subtitle corrections and 14% of the blurs, whereas the noise model sets its level from each pair without tuning. Without the colour model, colour grading was no longer recognized as such (none typed correctly; 79% were still flagged as other changes), and the level shifts of transcoding raised the residual everywhere, so that the fitted noise model rose with them and small changes such as subtitle corrections (30%) fell below the threshold. Replacing the typing forest by hand-written rules found many more of the small edits, 76% of the blurs and 98% of the subtitle corrections instead of 33% and 65%, which shows that the forest rejects a good part of the real changes as coding noise; but without the forest every noise tube was reported, 12.91 items per unedited copy, and the edit-level F1 fell to 0.77.

### 7.5 Sensitivity

**Recognition errors.** Fig. 7 varies the error setting of the recognition channel from 0 to 15% on the 160 pairs of seeds 101 and 102, with the picture analysis switched off so that only the script and audio channels count. The proposed check lost little as the transcripts got worse: its F1 on changed words went from 0.87 with exact transcripts to 0.84 at 15%, and it reported no false word item on any unedited copy at any setting. Without the audio confirmation the F1 fell to 0.78 and the unedited copies received 3.38 false word items each at 15%; comparing characters instead of pinyin cost a similar amount of F1 (0.76), mostly through precision (0.65 against 0.80), because homophone confusions next to real audio changes become extra items. Text-diff degraded fastest, from 0.83 to 0.57, with 12.38 false items per unedited copy.

![](figures/fig7_cer.png){width=82%}

Figure 7. Script check under recognition errors (seeds 101 and 102, picture analysis off). (a) F1 on changed words; (b) items of word-changing types reported on unedited copies. The horizontal axis is the error setting of the recognition channel; the realized character error rate is slightly higher (6.8% at the default setting of 6.5%).

**Correlation of recognition errors.** The channel lets B repeat A's recognition of unchanged audio with probability $\rho$. With $\rho = 0$, every character of B is recognized independently, the hardest case for a transcript comparison; the F1 of the proposed check on changed words was 0.85, against 0.85 at the default $\rho = 0.8$, and the false word items on unedited copies rose only from 0.00 to 0.03 per copy. Without the audio confirmation they rose to 6.13 per copy at $\rho = 0$, against 1.28 at $\rho = 0.8$. The audio confirmation thus makes the result largely independent of how consistent the recognizer is, which is the assumption the replays cannot verify.

**Picture threshold.** Varied on seed 101, the threshold $\tau$ of Section 5.1 mattered little between 3 and 6: the share of local picture edits found was 69%, 72%, 75% and 69% for $\tau$ = 3, 4, 5 and 6, the edit-level F1 stayed between 0.89 and 0.90, and the unedited copies received 0.25 items each at every setting, all of them audio items. A lower threshold produces more and larger tubes, which the forest, trained at $\tau = 4$, rejects together with some real changes; a higher one loses faint changes. The default lies in the flat part of the range.

**Edit length and encoding.** Fig. 8(a) shows that the proposed method found short edits as well as long ones: 95% of the 133 edits shorter than 0.5 s, which are re-dubbed, cut or muted words of one or two characters (70 re-dubs, 37 cuts and 26 mutes). DTW+text found 100% of them through its transcript part, at the price of the false items reported in Section 7.1, and VCL 29%. Fig. 8(b) shows that the false items on unedited copies came almost entirely from copies whose audio was coded at 48 kbit/s: 57 of the 60 items, or 2.28 per copy, against 0.04 at 64 kbit/s and 0.07 at 96 kbit/s. Low-bit-rate AAC leaves artefacts at transients that the audio comparison takes for short changes, which it then types as re-voicing.

![](figures/fig8_length_crf.png){width=82%}

Figure 8. (a) Share of the true edits found by length (seconds on the A axis for cuts and trims, on the B axis otherwise). (b) Items reported on the unedited copies by the audio bit rate of B.

### 7.6 Processing time

In a separate run over 20 pairs on one core of a desktop processor (AMD Ryzen 5 3600), with the numerical libraries limited to one thread and the machine otherwise lightly loaded, a minute of edited video took 9.0 s: 0.96 s for decoding and fingerprints, 0.26 s for the joint alignment, 7.78 s for the picture analysis and 0.01 s and 0.01 s for the audio and script checks. The method thus ran about 6.7 times faster than real time on one core, not counting speech recognition, which the replays simulate and which in operation adds the recognizer's own processing time. The picture analysis dominated because it compares every analysis frame of B with three frames of A at nine shifts.

### 7.7 An edit report

Fig. 9 shows the report for one reported pair, a government notice with six edits. Between the two timelines, the kept segments show where each part of B came from; the cut and the trim appear on the A timeline, and the picture and script items are listed in lanes below B with their types and, for script changes, the old and the new words as the recognizer heard them. B reads the report from left to right and watches only the flagged stretches.

![](figures/fig9_report.png){width=88%}

Figure 9. Edit report of pair 102/notice0_B2, chosen as the first reported pair with edits of all three families and at least six edits, every edit found with the right type and every reported item correct; it illustrates the report, not typical accuracy. Grey bands connect the kept segments of A and B, and red blocks mark the cut and the trim in A. The lanes below B list picture items (navy) and re-dubbed words (purple) with the old and new words as the recognizer heard them: the first re-dub replaced the county name 青屿县 by 澜川县, the second the numeral 五 by 二, and both are shown with recognition errors (for example 挽 for 五 and 贰 for 二). The sticker added to the whole video is reported in two parts, one on each side of the cut.

## 8. Discussion

The results answer the three questions of the introduction. First, the pinyin script anchors keep the alignment correct where frames alone fail: without them, the timeline F1 fell by 42 points overall and, in lectures, from 0.77 to 0.00. Second, the audio-confirmed comparison keeps the real changes of the words and rejects recognition errors: no false word item was reported on an unedited copy at any recognition error setting up to 15%, while the F1 on changed words fell only from 0.87 to 0.84, and without the confirmation the unedited copies of the ablation received 1.69 items each instead of 0.41. Third, the whole method found 92% of the edits at a precision of 0.90 (0.83 under the strict count), well ahead of the five baselines, and reported 0.75 items per unedited copy against more than five for the baselines that compare transcripts.

The two observations behind the method thus correspond to two uses of the script that the evaluation separates. The script helps to align: a set of script anchors pins the position of a sentence to within the timestamp error of the recognizer, which is what allows a cut of one or two characters in a static shot to be placed (Fig. 5(b)). And it is a channel of modifications in its own right: a re-dubbed number or a muted word changes what a video says without any change of the pictures. Neither use works with a plain transcript comparison. The cross-modal rule of Eq. (12), that identical audio cannot change the words, is what turns a recognizer with a character error rate of about 7% into a usable check, and comparing on pinyin removes the homophone confusions that make up about half of the recognizer's errors.

The weaknesses are as instructive. Typing is clearly harder than finding: the typed F1 of 0.64 is far below the edit-level F1 of 0.91. Of the 2466 items reported on edited versions, 876 lay on a true edit but carried the wrong type, and two confusions account for most of them. Material inserted from another video of the same series is partly aligned to A, because it shares set phrases and layouts, and is then reported as a re-dubbed, re-scored or reframed passage instead of an insertion or replacement (512 of the mistyped items lie on insertions and replacements); the report still points B to the right stretch, but under the wrong name. Re-voicing and replaced music are separated by a rule on the pauses of the narration that does not always hold (87 items, besides 66 re-dubbing items on re-voiced or re-scored stretches), and speed changes account for another 66. Small picture edits are a different weakness, because they are missed rather than mistyped: 33% of blurs and 62% of subtitle corrections were found, mainly because the typing forest had only 11 blur tubes and 19 subtitle tubes to learn from and rejected many real changes as coding noise; on seeds 101 and 102, hand-written rules instead of the forest found 76% of the blurs and 98% of the subtitle corrections, against 33% and 65% with the forest, though together with every noise tube. More training material, drawn from the centre's own revisions, and a finer analysis of the subtitle band are the obvious remedies. Most of the false items were short audio differences typed as re-voicing, which AAC coding at 48 kbit/s produces at transients; they are cheap to dismiss for B, but they are the main reason that only 78% of the unedited copies came out clean. Finally, a re-dubbed character that keeps the initial or the final of the old one, such as 需 for 不 or 三 for 四, costs only 0.6 and is dismissed even when the audio confirms the change: 10 of the 129 re-dubs in the replays were of this kind, and only 2 of them were found with the right type. Accepting confirmed runs from a lower cost would include them; it was not evaluated, because the thresholds were fixed on the development replays.

For a media centre, the practical value lies in the report: B no longer needs to watch the whole edited version, because the report covers about as much of B as has truly changed and states for each item what happened and where, with the old and new words of every changed sentence. Apart from the typing forest and the archive statistics of Eq. (4), which a centre can build from its own videos, the method needs no training, and it runs on ordinary computers (Section 7.6).

### 8.1 Limitations

The evaluation has several limitations. First, the videos were replays of synthetic edit projects. Their pictures are rendered scenes, which are simpler than camera footage, and their narration is a speech-like signal without words; the transcripts therefore came from a recognition channel calibrated to published error rates rather than from a recognizer, and the correlation of recognition errors between the two versions ($\rho = 0.8$) is an assumption, examined in Section 7.5 but not measured. Real recognizers also make errors that depend on context in ways the channel does not reproduce. Second, the edits were drawn from a fixed catalogue. Picture-in-picture, mirroring, strong crops, re-recorded footage and generated content were not included, and a frame descriptor learned for copy detection [15] would be needed for heavier transformations of the picture. The timestamp jitter of the channel (up to 30 ms) is also smaller than the average shift of 71 ms reported for FunASR [12], so real timestamps would place cuts less precisely. Third, the typing forest was trained on development replays from the same generator, which flatters its accuracy, and the archive of Eq. (4) was built from development scripts that share their templates with the reported ones; on real material both would have to come from the centre's own edits and videos. The baselines are the authors' implementations of the published ideas, tuned on the same development replays, not the original systems. Fourth, the thresholds were set on one development draw of 24 originals, and the five reported draws share the generator, so the spread between draws (an F1 standard deviation of 0.02) understates the variation one would see across real archives. Fifth, the method compares two versions held by the same institution; it is not a forensic tool for videos whose original is unknown, which remains the domain of passive forensics [9, 10].

## 9. Conclusion

This paper set out to locate the edits between two versions of a video when the scripts, which show best whether a video now says something different, are available only as recognizer output whose errors both disturb the alignment and look like edits. Its solution rests on two observations: homophone errors vanish when the scripts are written in toneless pinyin, so pinyin trigrams can anchor the alignment alongside frame fingerprints, and a real change of the words changes the sound while a recognition error does not, so a script difference is accepted only when its phonetic cost exceeds what recognition errors produce or when the audio of the same span has changed. Cuts, trims, insertions, replacements, moves and speed changes are read off the alignment, and picture and audio changes inside the aligned parts are separated from re-encoding noise by models fitted to the pair. The ablation and the sensitivity study supported both observations: the script anchors carried the alignment through static shots, and the audio confirmation kept recognition errors out of the report up to a recognition error rate of 15%. On 400 calibrated replays of Chinese news, lectures, government notices and agricultural promotions, the method found 92% of 1,428 edits at a precision of 0.90 (F1 0.91), against 0.72 for the best combination of existing tools, and it reported 0.75 items per unedited copy where transcript-based tools reported more than five; picture-only tools reported fewer, but found far fewer edits. Typing the edits correctly (F1 0.64) and finding small picture edits remain the main open problems. Future work will evaluate the method on camera footage with real speech and real recognizers, add a learned frame descriptor for heavier transformations, and read edit decisions directly from the project files of editing tools when they are available.

## Acknowledgements

The authors thank the editors and reviewers of the Jinxiu Rongmei production team for discussions of their revision workflow, and the students of the School of Journalism and Communication who tested early versions of the edit report.

## Funding

This work was supported by the Research Fund for Converged Media Technology of Yizhou University of Media and Communication (Grant No. YZMC2025-RT-031) and by a research contract with Jinxiu Rongmei Technology Co., Ltd. (Contract No. JXRM-2025-07).

## References

[1] China Internet Network Information Center (CNNIC), 2026. The 57th Statistical Report on China's Internet Development. CNNIC, Beijing.

[2] Yi, J., Bai, Y., Tao, J., Ma, H., Tian, Z., Wang, C., Wang, T., Fu, R., 2021. Half-truth: A partially fake audio detection dataset. In: Proceedings of Interspeech 2021, Brno, Czechia (ISCA), pp. 1654–1658.

[3] Yi, J., Fu, R., Tao, J., Nie, S., Ma, H., Wang, C., Wang, T., Tian, Z., Bai, Y., Fan, C., et al., 2022. ADD 2022: The first audio deep synthesis detection challenge. In: Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2022), Singapore, pp. 9216–9220.

[4] Jiang, Y.-G., Jiang, Y., Wang, J., 2014. VCDB: A large-scale database for partial copy detection in videos. In: Computer Vision – ECCV 2014, Lecture Notes in Computer Science, vol. 8692. Springer, Cham, pp. 357–371.

[5] He, S., Yang, X., Jiang, C., Liang, G., Zhang, W., Pan, T., Wang, Q., Xu, F., Li, C., Liu, J., et al., 2022. A large-scale comprehensive dataset and copy-overlap aware evaluation protocol for segment-level video copy detection. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR 2022), New Orleans, LA, USA, pp. 21054–21063.

[6] He, S., He, Y., Lu, M., Jiang, C., Yang, X., Qian, F., Zhang, X., Yang, L., Zhang, J., 2023. TransVCL: Attention-enhanced video copy localization network with flexible supervision. In: Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-23), 37(1), pp. 799–807.

[7] Tan, H.-K., Ngo, C.-W., Hong, R., Chua, T.-S., 2009. Scalable detection of partial near-duplicate videos by visual-temporal consistency. In: Proceedings of the 17th ACM International Conference on Multimedia (MM '09), Beijing, China, pp. 145–154.

[8] Douze, M., Jégou, H., Schmid, C., 2010. An image-based approach to video copy detection with spatio-temporal post-filtering. IEEE Transactions on Multimedia, 12(4), 257–266.

[9] Li, S., Huo, H., 2021. Frame deletion detection based on optical flow orientation variation. IEEE Access, 9, 37196–37209.

[10] Yang, Q., Yu, D., Zhang, Z., Yao, Y., Chen, L., 2021. Spatiotemporal trident networks: Detection and localization of object removal tampering in video passive forensics. IEEE Transactions on Circuits and Systems for Video Technology, 31(10), 4131–4144.

[11] Myers, E.W., 1986. An O(ND) difference algorithm and its variations. Algorithmica, 1(1–4), 251–266.

[12] Gao, Z., Li, Z., Wang, J., Luo, H., Shi, X., Chen, M., Li, Y., Zuo, L., Du, Z., Zhang, S., 2023. FunASR: A fundamental end-to-end speech recognition toolkit. In: Proceedings of Interspeech 2023, Dublin, Ireland (ISCA), pp. 1593–1597.

[13] An, K., Chen, Q., Deng, C., Du, Z., Gao, C., Gao, Z., Gu, Y., He, T., Hu, H., Hu, K., et al., 2024. FunAudioLLM: Voice understanding and generation foundation models for natural interaction between humans and LLMs. arXiv preprint arXiv:2407.04051.

[14] Chou, C.-L., Chen, H.-T., Lee, S.-Y., 2015. Pattern-based near-duplicate video retrieval and localization on web-scale videos. IEEE Transactions on Multimedia, 17(3), 382–395.

[15] Wang, W., Zhang, W., Sun, Y., Yang, Y., 2021. Bag of tricks and a strong baseline for image copy detection. arXiv preprint arXiv:2111.08004.

[16] Liang, X., Liu, W., Zhang, X., Tang, Z., 2024. Robust image hashing via CP decomposition and DCT for copy detection. ACM Transactions on Multimedia Computing, Communications, and Applications, 20(7), 1–22.

[17] Pu, H., Huang, T., Weng, B., Ye, F., Zhao, C., 2021. Overcome the brightness and jitter noises in video inter-frame tampering detection. Sensors, 21(12), 3953.

[18] Wang, Z., Bovik, A.C., Sheikh, H.R., Simoncelli, E.P., 2004. Image quality assessment: From error visibility to structural similarity. IEEE Transactions on Image Processing, 13(4), 600–612.

[19] Wu, J., Shi, G., Lin, W., Liu, A., Qi, F., 2013. Just noticeable difference estimation for images with free-energy principle. IEEE Transactions on Multimedia, 15(7), 1705–1710.

[20] Chen, H., Qi, Z., Shi, Z., 2022. Remote sensing image change detection with transformers. IEEE Transactions on Geoscience and Remote Sensing, 60, 1–14.

[21] Yao, L., Wang, W., Jin, Q., 2022. Image difference captioning with pre-training and contrastive learning. In: Proceedings of the AAAI Conference on Artificial Intelligence (AAAI-22), 36(3), pp. 3108–3116.

[22] Zhu, W., Huang, Y., Xie, X., Liu, W., Deng, J., Zhang, D., Wang, Z., Liu, J., 2023. AutoShot: A short video dataset and state-of-the-art shot boundary detection. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops (CVPRW 2023), Vancouver, BC, Canada, pp. 2238–2247.

[23] Gao, Z., Zhang, S., McLoughlin, I., Yan, Z., 2022. Paraformer: Fast and accurate parallel transformer for non-autoregressive end-to-end speech recognition. In: Proceedings of Interspeech 2022, Incheon, Korea (ISCA), pp. 2063–2067.

[24] Bu, H., Du, J., Na, X., Wu, B., Zheng, H., 2017. AISHELL-1: An open-source Mandarin speech corpus and a speech recognition baseline. In: 2017 20th Conference of the Oriental Chapter of the International Coordinating Committee on Speech Databases and Speech I/O Systems and Assessment (O-COCOSDA), Seoul, Korea, pp. 1–5.

[25] Zhang, B., Lv, H., Guo, P., Shao, Q., Yang, C., Xie, L., Xu, X., Bu, H., Chen, X., Zeng, C., et al., 2022. WenetSpeech: A 10000+ hours multi-domain Mandarin corpus for speech recognition. In: Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP 2022), Singapore, pp. 6182–6186.

[26] Tang, Z., Wang, D., Huang, S., Shang, S., 2024. Pinyin regularization in error correction for Chinese speech recognition with large language models. In: Proceedings of Interspeech 2024, Kos, Greece (ISCA), pp. 1910–1914.

[27] Han, T., Xie, W., Zisserman, A., 2022. Temporal alignment networks for long-term video. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR 2022), New Orleans, LA, USA, pp. 2896–2906.

[28] Wang, A., 2003. An industrial-strength audio search algorithm. In: Proceedings of the 4th International Conference on Music Information Retrieval (ISMIR 2003), Baltimore, MD, USA, 27-30 October 2003.
