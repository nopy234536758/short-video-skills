---
name: video-art-direction
description: Fill-in-the-blanks art direction (DA) template for a short vertical video series (TikTok, Reels, Shorts). Copy it once per channel, fill the blanks, then apply it unchanged to every edit, brief, retouch and pre-delivery check of that channel.
---
# Video art direction: one fixed DA per channel

A channel needs ONE art direction that never changes from video to video. Copy this file to
`skills/da-<channel>/SKILL.md`, replace every `<...>`, and treat the result as frozen.
Feedback is handled *inside* the DA (more motion, more SFX, less text), never by inventing a new look.

## 0. Hard rules (paste into every editing brief)
- Vertical **1080x1920, 60 fps**, duration **<min>-<max> s** (if monetized, often >= 60 s; aim 61-65 s).
- End cut **0.05-0.10 s after the last word**. No tail, no outro card.
- Full screen, **one shot at a time**: no split screen, no picture-in-picture, no black bars.
- **Nothing static.** No frame frozen longer than ~0.1 s; diagrams move too. "Dynamic but stable": no gratuitous shake or rotation.
- **Text budget** (section 4): subtitles + numbers + rare titles. Nothing else.
- **One sound = one visible event.** A sound with nothing happening on screen feels like it came from nowhere.
- Real footage share: **>= <30-50> %** of the duration. 100 % motion design reads as cheap.
- No AI-generated footage of real people, no mirrored clips (logos, flags, markings become wrong), no clips lifted from other creators.

## 1. Look
- Background for motion-design shots: `<gradient colors, e.g. dark navy top to near-black bottom>` with a slow drifting halo that pulses on the beat.
- Palette (max ~6 colors + white + ink): `<hex list>`. Accent for key numbers: `<hex>`; alarm color: `<hex>`.
- Icons / pictograms: `<flat drawn | detoured objects | official emoji set>`. Pick one family and stick to it.
- Shadows: `<soft drop shadow | hard offset shadow>`; no random glows.
- Real-footage grade: `<one fixed grade, e.g. +contrast, +vibrance, slight teal/orange>`, same on every shot.
- Each element appears **on the word that names it**, never before the voice says it.

## 2. Shots and rhythm
- One shot every **<1.5-2.5> s** on average (min ~0.6 s, max ~3.3 s). Cut on words.
- Alternate blocks: 2-4 real shots, then 1-3 motion-design shots.
- First **2.5 s = real footage**, subject BIG from frame 0, outside the subtitle band. Frame 0 already full (no pop-in on the first frame).
- Real sources: official / high-resolution. Crop landscape to 9:16 only from 4K; otherwise use a framed card over a blurred copy. Convert HDR to SDR. Never slow a clip below 1.0x (or at most a hair, only to avoid a frozen last frame).
- Start each shot inside one continuous segment of the source; never cross a cut in the source.
- Optional callback: reuse the hook shot on the last sentence.

## 3. Motion
- Allowed transitions: `<e.g. hard cut with flash + small zoom, zoom in, zoom out, slide left/right/up/down>` with motion blur, 3-5 frames out / 5-10 in at 60 fps.
- Banned transitions: `<e.g. spins, diagonals, glitch, shake>`. No transition between two cuts of the same clip.
- Camera life: slow drift + base zoom ~105 % on every shot; a punch-in (+3-6 %, eased) on strong words and numbers; never more than ~0.8 s without a camera accent.
- Image pulse on the music beat (very small, ~0.5 % scale), stronger on diagrams.
- No gratuitous zoom: every punch is tied to a word.

## 4. Text on screen (strict budget)
- **Subtitles:** one word at a time, `<font, weight>`, `<size ~70-115 px>`, `<color>`, `<outline/shadow>`, pop-in ~70 ms.
  Position: **centered x = 540, y = <960-1120>** (slightly below center). Always on top, never affected by camera moves.
  Numbers as digits, units glued ("9 G", "300 KM/H"). Keep the subtitle band clear of important content.
- **Numbers / counters:** the only extra text. Count up on the word, land bigger in the accent color with an impact. Placed just above the subtitles (y ~ <800-920>). Mute the subtitle of that same word.
- **Big titles:** rare (max ~1 per 10 s), only a word the voice is saying, same zone as numbers, each with its own SFX.
- Max **2 text elements per frame**. No permanent title, no labels, no series name, no price tags or stamps.

## 5. TikTok safe zones
- Keep anything important inside **x 120-960, y 240-1500**.
- Top ~7.5 % (status bar, tabs) and bottom ~22 % (caption, sound bar) are unsafe.
- Right column (x > ~956, y ~576-1500) is covered by like/comment/share buttons.
- Ads (In-Feed) are stricter: content in x 120-960, y 240-840.

## 6. Sound
- **Voice-off:** no EQ or effects unless the DA says so. Remove silences longer than **~0.3 s** (keep ~0.10-0.12 s of air), then ONE speed change (x1.0-1.2, a quality time-stretch; avoid artifacts). Transcribe with word timestamps: everything syncs to words.
- **Music:** always under the voice, **voice ~6-9 dB above** in the speech band (1-8 kHz). Drop on a strong word; duck the music ~0.4 s before big impacts; short fade at the end. Never the same track twice in a row.
- **SFX layer 1 (events):** one sound per visible event: pop per object, tick per counter step, impact per strong word, real sound on real footage (engine, crowd...). ~-10 to -16 dB under the voice.
- **SFX layer 2 (cuts):** a transition sound on every cut (a granular "transform" texture on moving transitions, click/glitch on hard cuts), a click per diagram element, a riser ~0.9 s before each reveal. Pan alternately ±0.25, >= 0.11 s between two sounds.
- Banned sounds: `<e.g. generic whooshes>`.
- Master: **~-14.5 to -15 LUFS** integrated, true peak <= -1 dBTP.

## 7. Export
H.264 High, level 4.2, 1080x1920, **60 fps**, 2-pass **~6 Mbps** (maxrate ~7 Mbps, bufsize ~12 Mbps), GOP 2 s, yuv420p,
AAC 192 kbps, faststart. Force the duration explicitly. Too high a bitrate gets recompressed by the platform and can stutter.
Name files `<channel>_<YYYY-MM-DD>_<n>_v<k>.mp4`; a new version never overwrites the previous one.

## 8. Pre-delivery checks
1. Duration within the channel rule; ends right after the last word.
2. Contact sheet (one frame per shot): no black/green edges, no dark-on-dark, no stray text, no faces if banned, no mirroring, no upscale blur.
3. Safe zones respected; subtitle band clear.
4. No silence > 0.3 s in the voice; transcribe the final mix: every word intelligible.
5. No frozen frame > 0.1 s; every sound has its visible event; loudness on target.
6. Render a 10 s test and look at 3 frames before the full render.

## 9. Never change (fill in)
`<background> · <palette> · <subtitle font/size/position> · <number style> · <hook device> · <transition list> · <grade> · <music/voice gap> · <SFX layers> · <export>`
