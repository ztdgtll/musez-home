# Voice-call suppression (S) — resolved, Nov 12, 2026

Continuation of [voice-call-gate-2026-11-06.md](voice-call-gate-2026-11-06.md),
where **S** (`hatch.voice.input_suppressed`) was left open: frequent,
criteria unpublished, verdicts alternating within single calls under one
configuration. It is now characterized, A/B-tested and worked around
locally. Same rule as the rest of this repo: what was measured, what it
does and does not prove.

## The trigger

The installed Muse Gadgets SDK (0.1.0) opens every voice session with a
hardcoded device hint: `musegadget/voice_call.py`, `VoiceCall._start()`,
sends the `hatch.voice.call.start` event with
`device: "mcu-wearable"`. Nothing in our code set or could configure that
value. The lead came from the community: in
[muse-gadget-sdk issue #344](https://github.com/facebookincubator/muse-gadget-sdk/issues/344),
@exrector identified the hint as the trigger on an iOS client and
@AlalunaVic confirmed it on ESP32-S3 hardware. Meta has not commented on
the issue; the server-side criteria remain unpublished.

## The A/B

Four live calls from the room, one variable changed at a time, real
speech throughout (~3 minutes each), suppressions counted in the runner
log:

| # | Microphone | Session hint | `input_suppressed` |
|---|------------|--------------|--------------------|
| 1 | ReSpeaker XVF3800 array (ALSA) | `mcu-wearable` | 10 |
| 2 | M5StickS3 PTT (UDP) | `mcu-wearable` | 7 |
| 3 | M5StickS3 PTT (UDP) | omitted | **0** |
| 4 | ReSpeaker XVF3800 array (ALSA) | omitted | **0** |

What this proves: on this client, the hint alone tracks the
suppressions — changing the microphone moved the count (10 → 7) without
removing the effect; removing the hint removed it for both microphones.
What it does not prove: anything about the server's intent or criteria,
or that the effect holds for every client and session length. Samples
are single sessions; reply lengths in the no-hint calls stayed normal
(a concern raised in the issue thread).

## The workaround, adopted

Without editing the SDK: subclass `VoiceCall`, override `_start()`
replicating the SDK method verbatim except that the start event omits
the `device` key (kept switchable for future A/Bs). Adopted into the
production runner on 2026-11-12 after the offline start-event tests
matched the SDK's event byte-for-byte in the `mcu-wearable` variant;
the same evening's live acceptance call on the production path ran
clean. If Meta fixes the hint upstream, the override can simply be
dropped.

Confirmation posted back to issue #344:
https://github.com/facebookincubator/muse-gadget-sdk/issues/344#issuecomment-6842895994

## Also closed tonight

- **Split-route decision** (left open Nov 6): playback returned to the
  USB DAC route (UGREEN/KT → Echo Studio line-in) with the far-end
  reference feed to the array back ON — the topology the AEC was
  designed around. The array's own output, used since Nov 6, sounded
  worse and is no longer the call path.
