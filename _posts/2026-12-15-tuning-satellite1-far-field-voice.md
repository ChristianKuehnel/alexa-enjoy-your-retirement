---
layout: post
title: "Hey, over here! Can you hear me now, Satellite1?"
---

## The short version

My Satellite1 and I are in a long-distance relationship. We’re four metres apart. Rather than spend an evening repeating myself, I recorded what all four microphones heard and let my PC replay the takes through different setups. The surprise: taking out a built-in microphone boost meant **eight fewer word errors** across nine recordings, while my voice came through at nearly the same volume.

- **Same speech, different settings:** Every setup gets the exact same performance. The PC counts the mistakes. A winner still has to do it again on fresh recordings.
- **The quiet favorite:** I tried 24 settings in one automated search, and nothing beat the plain East/West microphone pair with no extra boost. The fancier four-mic setup made more mistakes in a separate test. Alexa can keep her shifts until I know the Satellite1 can get the right thing done, even with music playing.
- **Want to try it?** [See what changed in the firmware][firmware-pr] or [download the Satellite1 test build][firmware-release].

![A Satellite1 sits on a bedside table while someone calls to it from the far doorway, with a measuring tape stretched across the bedroom floor.]({{ '/assets/images/satellite1-doorway.webp' | relative_url }})

## The long version: From low-hanging fruit to buried roots

After [picking the low-hanging fruit]({{ site.baseurl }}{% post_url 2026-11-26-the-low-hanging-fruit %}), I thought I’d keep adding things my speaker could do. But another clever command won’t help if it can’t reliably understand the ones it already knows. Before I add more features, I want to fix the path from what I say to what Home Assistant actually does. I started digging into the audio that reaches speech-to-text and went far enough down that rabbit hole to find the roots.

I’m doing most of this work with AI. It wrote all the implementation code for these experiments; I bring the ideas, set the direction and ground rules, and decide what to test next. Is the code any good? I honestly don’t know yet. Right now I care about finding the audio pipeline that gives Home Assistant the best chance of getting my commands right. Once I know what’s worth keeping, I can come back and polish the code.

## Why four metres?

When I [started this project]({{ site.baseurl }}{% post_url 2026-11-20-alexa-enjoy-your-retirement %}), I liked the sound of the Futureproof Homes Satellite1, but I couldn’t count on it to get my commands right. Four metres is the distance I care about most: can I speak naturally from bed or near the doorway and have Home Assistant do what I asked, as reliably as my Amazon Echo?

The wake word works well for me. The trouble starts after the Satellite1 wakes up: speech-to-text might hear “five minutes” when I said “fifteen minutes,” or Home Assistant might get the words right and still miss what I’m asking it to do. I started with the audio that reaches speech-to-text. If I flash different firmware and say the command again, I’m also changing how loudly I speak, where I’m facing, and exactly how I say it. I wanted to take that variation out of the comparison and ask: **what does each audio pipeline give the speech recognizer when the microphone input is exactly the same?**

## Record the microphones before processing

I made nine ten-second recordings in one room, all with my own voice. Each original WAV contains six channels at 16 kHz in 32-bit PCM: four raw microphones and two digital reference channels carrying what the device sends to its own speaker. The takes include speech facing the device from about four metres, speech directed toward the ceiling from bed, and speech from the doorway. I corrected the transcripts by hand; together they contain 145 reference words.

Saving each raw microphone separately is the key. If I’d saved only the processed mono stream Home Assistant normally receives, the device would already have picked a microphone pair, filtered the signal, and adjusted the gain. I couldn’t go back and ask what a different pair would have heard. With the raw channels I can make that decision again as many times as I like. I measured the original WAVs and amplified separate copies when I wanted to listen.

The [raw capture and replay work][capture-pr] runs the firmware’s audio-processing code and XMOS DSP libraries on a host computer. It feeds samples into the replay from the beginning of each take with a fresh filter state, then cuts out the same annotated speech interval for each candidate. The PC can try a change in routing, bypass a filter, or render an intermediate stage without touching the installed firmware. This models the audio processing; the device’s real-time behavior and wake-word detector are still hardware tests.

## Decide what “better” means

The standard two-mic pipeline uses a fixed East/West pair. Audio passes through echo cancellation, which uses the device’s speaker reference; interference cancellation, which uses a second signal to help isolate speech; noise suppression; and automatic gain control, which adjusts the output level for recognition. I compared the full chain with its intermediate stages, different microphone pairs, a four-mic pipeline that chooses a pair automatically, and a four-mic beamformer.

My main score was **word error rate (WER)**: count the substitutions, deletions, and insertions needed to turn a transcript into the reference, then divide by the number of reference words. I pool the error counts and reference words across the takes, so a short clip and a long clip don’t each get the same weight. I also track character error rate (CER) and inspect individual transcripts. WER treats a wrong timer duration as a one-word mistake, even though it matters much more to me than a missing filler word.

For recognition I used Whisper through Wyoming on my server (`TheTobyB/whisper-large-v3-turbo-german-ct2`, with German explicitly selected) and Parakeet TDT 0.6B v3 INT8 locally as a second check. I compared the pipelines at their normal output levels and, for selected comparisons, with active speech matched to −26 dBFS at the recognizer. The first comparison tells me what the pipeline naturally delivers. The second helps me see whether the ranking survives when I take away the simple advantage of being louder.

## What actually helped: removing the fixed boost

The raw files sounded startlingly quiet. Active sections on the East microphone were typically around −60 dBFS. That describes the digital samples relative to full scale; it doesn’t tell me how loudly I spoke in the room. In the direct four-metre take, my voice was still about 22 dB above the recorded background across the microphones. A quiet file can contain usable speech.

There was about 7 dB more background on the West microphone than on the others in some quiet takes, so I tried North/South. With the full pipeline it made more word errors. I saw the same disconnect inside the chain: noise suppression made pauses quieter, but that didn’t consistently reduce recognition errors. A quieter gap between words doesn’t tell me whether the next consonant survived the filter.

The most useful comparison came from looking at gain in two different places. The pinned development firmware multiplied the microphone samples by 10 (+20 dB) *before* processing, then still ran automatic gain control at the end. I compared the exact same East/West chain at 10× and at 1×, or *unity gain*, which leaves the incoming samples at their original level.

| Same development pipeline, nine recordings | 10× input gain | 1× input gain |
|---|---:|---:|
| Whisper word error rate | 17.24% (25/145) | 11.72% (17/145) |
| Character error rate | 12.19% | 7.10% |
| Median background in speech pauses | −21.34 dBFS | −34.55 dBFS |
| Median active speech level | −9.16 dBFS | −9.74 dBFS |

The final speech level changed by only about 0.6 dB, but the pauses became about 13 dB quieter. I also tried 2× and 4× on the tuning subset; neither beat 1×. On the four takes set aside for an internal check, 1× was ahead by only one or two word errors, depending on the run. Whisper sometimes gave me different transcripts on byte-identical input. Replay lets me verify that the recognizer received the same audio; it doesn’t guarantee that the recognizer will return the same words. Close results deserve another decode and a fresh recording session.

## Why four microphones didn’t win this round

Beamforming was the change I expected to help most. Sound from one direction reaches the microphones at slightly different times. A beamformer can use those differences to reinforce sound from that direction, but room reflections and where I’m facing change what reaches the array.

I compared three pipelines from the same development snapshot at 1× gain. I made two Whisper requests per distinct input. The denominator of 290 comes from decoding the same 145 reference words twice; it’s still nine recordings.

| 1× input gain | WER at normal output level | WER at matched speech level |
|---|---:|---:|
| Fixed East/West pair | 11.4% (33/290) | 10.3% (30/290) |
| Four mics, automatic pair selection | 13.4% (39/290) | 11.7% (34/290) |
| Four mics, beamforming | 16.6% (48/290) | 17.2% (50/290) |

Beamforming improved the median estimated speech-to-background contrast by about 4.4 dB over East/West, yet Whisper made more errors. On the direct four-metre take, the fixed and automatic pairs both got every word right. Beamforming made six errors across two decodes, even at matched levels. It did help Whisper on the take where I spoke toward the ceiling. Since the beamforming pipeline also feeds different signals into the interference canceller, I can’t pin the result on steering alone.

Parakeet also ranked East/West ahead of beamforming overall, but at matched levels the gap was just one word: 64 versus 65 errors out of 145. This Whisper build was much more accurate on these German clips, so I’m using it as my reference engine for now.

## From one-off experiments to an optimization problem

Once I had fixed inputs and a score, I could stop writing a new experiment for every idea. The question became: **among these settings, which pipeline makes the fewest word errors on the commands I actually say to this speaker?** That still starts with deciding where I need it to work. A search run on quiet speech from one room has no way to tell me which settings will work over music or with someone else’s voice.

The workflow has four parts:

1. **Fix the inputs and the baseline.** Keep the original WAVs, hand-corrected transcripts, and command boundaries. The replay guide has a sample label file: for each utterance, record the WAV filename, start and end times, what was said, and the intended command. Run the existing pipeline first so there’s a score every candidate has to beat.
2. **Describe the settings to try.** A JSON file tells the PC which microphones to route, which filter settings to vary, and which stages can be bypassed. For example, when automatic gain is enabled there’s no reason to try five different *fixed* gains; that parameter only applies when I choose fixed gain.
3. **Replay, score, and save each trial.** Optuna can run every combination in a small grid or use its TPE sampler to propose settings based on earlier scores when the search space is larger. Each trial renders the clips, sends them to the recognizer, and saves the settings, audio hashes, and per-recording scores. That makes a search resumable and lets me tell whether two settings produced identical audio, or whether an apparent win came down to one take. Candidates are ranked by pooled WER, with CER as a tiebreaker; clipping and nominal DSP delay can be set as limits.
4. **Freeze the finalists and check fresh recordings.** The tuning score tells me which settings to look at next. For a deployment decision, I want a new session the search hasn’t seen, followed by an end-to-end check on the device. Five tuning takes and four internal check takes from the same room and speaker are a useful way to exercise the method.

The first grid covered 24 combinations: interference cancellation on or off, noise suppression on or off, and six options for output gain (one adaptive mode and five fixed gains). I held the microphone pair, 1× input gain, and echo cancellation constant. On the five tuning takes, decoded twice, the existing East/West host baseline scored **7.59% WER (12/158)**. The top trial reproduced the baseline’s audio byte for byte. The best setting that produced different audio bypassed interference cancellation and scored **10.13% (16/158)**. I only ran this grid on the tuning set. It gave me a reason to keep the existing pipeline, and a way to ask the same question again once I have more representative recordings.

## Outlook: Why didn’t beamforming help at four metres?

I really expected beamforming to help from across the room. Instead, Whisper made more word errors with beamforming on my direct four-metre take, even though it helped when I spoke toward the ceiling. With only one recording facing the speaker at four metres, I don’t know how often that result would repeat.

I’ll keep experimenting, and I’ll probably need more recordings at different distances, from different angles, and with the Satellite1 playing music. I want to find out whether the beam is steering where I expect and whether the interference filter after it is changing the result. The current beamforming implementation may need some tweaking. More varied recordings should help me figure out where to start.

If you’re still here after all those decibels and error tables, I’m guessing you’re also trying to get this thing to do what you ask. I'll keep you posted on my findings on this blog.

## What’s working in your home?

If you’ve been tuning Home Assistant Voice, I’d love to hear what made your everyday commands more reliable. Did you move the speaker, change the audio processing or speech recognizer, or teach Home Assistant another way to understand what you meant? And if you’ve replayed the same recordings through different setups, what won in your room? I’m just as curious about the promising changes that didn’t help.

Share your results in the [optimizer discussion][optimizer-issue]. Even one before-and-after command is useful: what you said, what the recognizer heard, and what Home Assistant actually did.

## Firmware, downloads, and experiment notes

- [Read the pinned 1× XMOS firmware source][firmware-source] and [review the gain change][firmware-pr].
- [Open the test release `dev-20261214-df1305c`][firmware-release] (`v1.1.0-dev.26`, an unsigned development build). It includes SHA-256 checksums and two XMOS images: [download the upgrade image][upgrade-bin] or [download the factory image][factory-bin].
- [Read the raw capture and PC replay guide][replay-guide], [see the benchmark results and variant settings][benchmark], or [follow the optimizer discussion][optimizer-issue]. The original voice recordings and the optimizer implementation are still local; the replay guide shows how to get started with your own recordings.
- [Follow the upstream Satellite1 four-microphone discussion][four-mic-issue].

[firmware-source]: https://github.com/ChristianKuehnel/Satellite1-XMOS/tree/df1305cef1e89204e68e4beaebbe529d32a30768
[firmware-pr]: https://github.com/ChristianKuehnel/Satellite1-XMOS/pull/7
[firmware-release]: https://github.com/ChristianKuehnel/Satellite1-XMOS/releases/tag/dev-20261214-df1305c
[upgrade-bin]: https://github.com/ChristianKuehnel/Satellite1-XMOS/releases/download/dev-20261214-df1305c/satellite1_firmware_fixed_delay.upgrade.bin
[factory-bin]: https://github.com/ChristianKuehnel/Satellite1-XMOS/releases/download/dev-20261214-df1305c/satellite1_firmware_fixed_delay.factory.bin
[capture-pr]: https://github.com/ChristianKuehnel/Satellite1-XMOS/pull/6
[replay-guide]: https://github.com/ChristianKuehnel/Satellite1-XMOS/blob/33eaa999bafe32edc2092d925c39997be5533267/tools/audio_eval/README.md
[benchmark]: https://github.com/ChristianKuehnel/Satellite1-XMOS/blob/33eaa999bafe32edc2092d925c39997be5533267/tools/audio_eval/experiments/far-field-results.md
[optimizer-issue]: https://github.com/ChristianKuehnel/Satellite1-XMOS/issues/8
[four-mic-issue]: https://github.com/FutureProofHomes/Satellite1-XMOS/issues/107
