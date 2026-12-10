---
title: "Building video subtitle burn-in with SRT, Canvas and MediaRecorder"
emoji: "🎬"
type: "tech"
topics: ["javascript", "ffmpeg", "webassembly", "video"]
published: true
---
A video subtitle burn-in pipeline looks deceptively small: parse a text file, find the cue that is active at time `t`, draw that cue over a frame, and encode the result. The difficult parts are not in that summary. They are in timestamp grammars that differ by one punctuation mark, cues that overlap or arrive out of order, text measurement that changes with the available font, browser encoders that only approximate the bitrate you asked for, and a recording clock that is tied to playback rather than to a deterministic frame counter.

This article works through those problems from an implementation point of view. Disclosure first: I work on Universal Media Downloader (UMD) at Design Oasis Co., and the concrete example later in the article is our own browser tool. The parsing, timing, rendering, and encoding discussion is generic and applies whether you use that tool, write your own Canvas renderer, or shell out to FFmpeg. The code snippets are small, self-contained illustrations of the algorithms, not a claim about the exact internal source of any particular product.

## What video subtitle burn-in actually commits you to

There are three common ways to ship captions, and they have very different failure modes.

- **Sidecar files** keep an `.srt` or `.vtt` file next to the media. The player parses and renders the text. This preserves selectability, search, user-controlled size and contrast, and multiple languages, but the pair of files can be separated, and many upload forms accept only one file.
- **Soft subtitles** mux a text track into a container such as MP4 or Matroska. The track travels with the media and can usually be toggled, but support depends on the container, the track codec (`mov_text`, WebVTT in MP4, ASS, and so on), and the player. Copying the file into a system that ignores the track silently loses the captions from the viewer's perspective.
- **Burned-in, or open, captions** composite the text into the pixels before encoding. Every player that can show the video shows the captions, in exactly the position and style you chose. In exchange, the text can never be turned off, resized, translated, searched, or corrected without re-encoding from the original, and the re-encode itself costs quality, time, and sometimes file size.

That trade is often correct for a short clip destined for a feed, a presentation, a kiosk, or a review copy where guaranteed visibility matters more than flexibility. It is usually the wrong archival format. An implementation should therefore never modify the source in place, and the user interface should say plainly that the overlay is permanent. Keeping the original video and the subtitle file is not housekeeping advice; it is the only way to revise a typo later.

Burn-in also changes what "correct timing" means. With a sidecar file, a player can shift cues by 300 milliseconds at playback time. Once text is in the pixels, any offset error, frame-rate assumption, or drift in the source is baked in. Most of the engineering below is about making those errors visible before the expensive encode, and about being honest where a browser pipeline can only approximate them.

## Parsing SRT and WebVTT without lying to yourself

SubRip (SRT) and WebVTT look similar enough that a single sloppy regular expression appears to work in a demo and then fails on real files. A minimal SRT cue is an index line, a timing line with a comma before the milliseconds, one or more text lines, and a blank line:

```text
12
00:01:04,200 --> 00:01:07,850
The recording clock is not
a frame counter.
```

WebVTT requires a `WEBVTT` header, uses a full stop before the milliseconds, makes the cue identifier optional, allows the hours component to be omitted, and permits cue settings after the end time, plus `NOTE`, `STYLE`, and `REGION` blocks that are not cues at all:

```text
WEBVTT

intro-12
01:04.200 --> 01:07.850 align:center line:90%
The recording clock is not
a frame counter.
```

### Normalize the container before you parse cues

A robust parser does a few boring things first. Strip a UTF-8 byte order mark if present. Normalize `\r\n` and lone `\r` to `\n`, because files move between Windows editors and Unix tooling constantly. Split on blank lines, but remember that a blank line inside cue text is not legal in either format, so block splitting is safe only after that normalization. In WebVTT, verify and remove the header and skip `NOTE`, `STYLE`, and `REGION` blocks explicitly rather than letting them fall through a timing regex and disappear by accident. Explicit skipping makes a later decision — for example, warning that styles were ignored — possible.

Timestamp parsing deserves its own function with its own tests. Do not parse `00:01:04,200` with `parseFloat` tricks, and do not assume two-digit hours, because long recordings and generated files can exceed 99 hours in principle, and WebVTT timestamps without hours are common in practice.

```js
function parseTimestamp(raw) {
  const m = /^(?:(\d+):)?([0-5]\d):([0-5]\d)[.,](\d{3})$/.exec(raw.trim());
  if (!m) return null;
  const [, h = "0", min, sec, ms] = m;
  return ((Number(h) * 60 + Number(min)) * 60 + Number(sec)) * 1000 + Number(ms);
}

// parseTimestamp("00:01:04,200") === 64200
// parseTimestamp("01:04.200")    === 64200
// parseTimestamp("00:01:64,200") === null
```

Working in integer milliseconds internally is worth the small inconvenience. Floating-point seconds invite comparisons such as `0.1 + 0.2 !== 0.3` at cue boundaries, and subtitle files only carry millisecond precision anyway. Convert to seconds at the boundary where an API demands it, such as `HTMLMediaElement.currentTime`, rather than storing floats throughout.

### Decide a policy for malformed and overlapping cues

Every parser needs an explicit policy for at least these cases:

1. A timing line that does not match the grammar.
2. An end time that is earlier than, or equal to, the start time.
3. Cues that are not sorted by start time.
4. Cues that overlap in time.
5. Empty text after markup is removed.
6. Duplicate or non-numeric SRT indices.

There is no universally right answer, but silently guessing is the worst one. A reasonable approach for a small browser tool is to drop unparseable blocks, sort by start time, reject or clamp non-positive durations, ignore the SRT index entirely (it is not timing information), and support non-overlapping plain-text cues only, stating that limit in the interface. A professional captioning application would instead surface each problem in a validation list and let an editor resolve it. What matters is that the renderer downstream can rely on an invariant. If the renderer assumes at most one active cue, the parser or a validation step must guarantee it.

Markup is another policy decision. SRT files in the wild contain `<i>`, `<b>`, `<font color=...>`, and ASS-style override tags such as `{\an8}`. WebVTT has its own cue markup, including `<v Speaker>`, `<c.class>`, and timestamp tags for karaoke-style highlighting. If your renderer paints plain text, strip markup deliberately and tell the user advanced styling is not imported. Do not pass cue text to `innerHTML` to get italics for free: a subtitle file is untrusted input, and that shortcut turns a caption into a script-injection and layout-injection surface. Canvas `fillText` treats the string as text, which is one of its quiet advantages.

```js
function plainText(lines) {
  return lines
    .join("\n")
    .replace(/\{\\[^}]*\}/g, "")     // ASS override tags
    .replace(/<[^>]*>/g, "")          // SRT / WebVTT inline tags
    .replace(/&lt;/g, "<")
    .replace(/&gt;/g, ">")
    .replace(/&amp;/g, "&")
    .trim();
}
```

Even that snippet is a policy, not a full WebVTT implementation: it does not implement every named entity, and it discards speaker information in a `<v>` tag. For a plain-text burn-in tool that may be acceptable. For an accessibility product, losing speaker identification would not be. Write the limitation down where users can see it, not only in a code comment.

## Timing: cues, clocks, and frame boundaries

Given sorted, non-overlapping cues in integer milliseconds, finding the active cue is a binary search, or, during monotonic playback, an advancing index. The boundary convention matters more than the search algorithm. The usual convention is a half-open interval, `[start, end)`: a cue ending at 7,850 ms and the next starting at 7,850 ms should never both be active, and there should be no one-frame gap invented by the comparison.

```js
function activeCue(cues, tMs) {
  let lo = 0, hi = cues.length - 1;
  while (lo <= hi) {
    const mid = (lo + hi) >> 1;
    const cue = cues[mid];
    if (tMs < cue.startMs) hi = mid - 1;
    else if (tMs >= cue.endMs) lo = mid + 1;
    else return cue;
  }
  return null;
}
```

The harder question is where `tMs` comes from. In a deterministic, frame-based pipeline — FFmpeg, or a WebCodecs decoder feeding an encoder — each frame carries a presentation timestamp, and the renderer asks which cue is active at that timestamp. Run the job twice and you get the same text on the same frames, subject to encoder determinism. In a real-time browser pipeline built on a `<video>` element, Canvas, `captureStream()`, and `MediaRecorder`, the clock is playback itself. You sample `video.currentTime` inside `requestAnimationFrame` or `requestVideoFrameCallback`, draw the current frame and cue, and the recorder encodes whatever the canvas stream delivers.

That has concrete consequences. If the tab is backgrounded, animation frames are throttled or stopped, so recording must happen with the tab visible. If the main thread stalls on a large layout or a garbage collection, a frame can be held longer than its nominal duration. If the source is 25 fps and the output is captured at 30 fps, frames are duplicated on a schedule decided by the browser, not by your code. Cue changes therefore land approximately, typically within a frame or two, rather than at a mathematically exact frame. For a 60-second social clip this is normally invisible. For frame-accurate broadcast work it is disqualifying, and no amount of interface polish changes that.

`requestVideoFrameCallback`, where available, is still the better hook because it fires for presented video frames and reports metadata including the media time, instead of firing on the display refresh whether or not a new frame arrived:

```js
function drawLoop(now, metadata) {
  const tMs = Math.round(metadata.mediaTime * 1000);
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
  const cue = activeCue(cues, tMs);
  if (cue) paintCue(ctx, cue.text, style, canvas);
  if (!video.ended) video.requestVideoFrameCallback(drawLoop);
}
```

A fallback to `requestAnimationFrame` and `video.currentTime` keeps the tool working in browsers without that callback, at the cost of redundant draws. Either way, preview and export should share the same `paintCue` function. Two renderers — an HTML overlay for preview and Canvas for export — will eventually disagree about wrapping or position, and the disagreement will be discovered by a user after a long encode. If an HTML preview is unavoidable for accessibility or performance reasons, derive both from the same measured line breaks.

## Styling text that survives real footage

Caption styling is a legibility problem before it is an aesthetic one. White text disappears on a bright sky; a fully opaque black bar hides a meaningful strip of the picture; a thin font at 360p turns to mush after encoding, because high-frequency text edges are exactly what a bitrate-starved encoder discards first.

### Size relative to the frame, not in absolute pixels

A font size chosen in CSS pixels means nothing once the output resolution changes. Express size as a fraction of frame height — for example, a cap height around 4 to 6 percent of height for typical captions — and derive pixels at render time. The same applies to margins, line height, padding inside the background box, and stroke width. A user-facing control can still say "small, medium, large" or show a percentage; internally it should be resolution-independent, or a preview at 1080p will not predict an export at 480p.

Position needs the same treatment, plus a safe area. Bottom-centered captions should sit above the bottom edge by a margin proportional to height, and a top position is genuinely useful when the lower third already contains a name strap, a score bug, or burned-in graphics from the source. Centering should be computed from measured text, not assumed.

### Wrapping is measurement, and measurement depends on the font

Canvas gives you `measureText`, which is accurate for the font actually loaded in that browser at that moment. That last clause matters: if you measure before a web font finishes loading, you measure the fallback. Await `document.fonts.ready`, or use a system font stack and accept that metrics differ between platforms.

Respect the author's line breaks first, then wrap any line that still exceeds the maximum width. Caption authors break lines at phrase boundaries for readability; reflowing the whole cue as one paragraph destroys that work.

```js
function wrapLine(ctx, line, maxWidth) {
  const words = line.split(/\s+/).filter(Boolean);
  const out = [];
  let current = "";
  for (const word of words) {
    const candidate = current ? current + " " + word : word;
    if (ctx.measureText(candidate).width <= maxWidth || !current) {
      current = candidate;
    } else {
      out.push(current);
      current = word;
    }
  }
  if (current) out.push(current);
  return out;
}
```

Note the `|| !current` guard: a single word longer than the line — a URL, a German compound, a hashtag — must go somewhere. Overflowing one line, shrinking the font for that cue, or breaking mid-word are all defensible; an infinite loop or a silently dropped word is not. Scripts without spaces, and right-to-left text, need more care than this snippet gives them. `Intl.Segmenter` can segment by word in modern browsers, and Canvas handles bidirectional shaping for a single `fillText` call, but line breaking for Japanese or Arabic captions is a feature to design and test, not a side effect to hope for.

### Contrast: box, stroke, or shadow

The three common treatments behave differently under compression. A semi-transparent background box gives the most predictable contrast and is kind to the encoder, because the text sits on a flat region; its cost is occluded picture. A dark stroke around light letters preserves more of the image but needs a stroke width that scales with font size, and thin strokes break up at low bitrates. A soft drop shadow looks gentle in a still frame and often fails on bright, busy footage.

Offering text color, background opacity, size, and position covers most real needs without pretending to be a full ASS style engine. If you offer a color picker, remember that users can pick yellow on white. That is their right in a creative tool, but sensible defaults — near-white text, a dark box at substantial opacity — should produce legible output with no adjustment at all.

## Canvas and MediaRecorder versus FFmpeg.wasm

There are two realistic architectures for doing this entirely on the client, and choosing between them is the main technical decision.

### The Canvas and MediaRecorder route

The browser decodes the source into a `<video>` element, you composite each frame on Canvas, `canvas.captureStream(fps)` produces a `MediaStream`, an audio track is added where possible, and `MediaRecorder` encodes WebM or, in browsers that support it, MP4.

Its strengths are substantial. There is no multi-megabyte WebAssembly download, no cross-origin isolation requirement, and no separate codec licensing question, because you use decoders and encoders the browser already ships. Hardware acceleration may be available for free. The code is ordinary JavaScript that most web developers can debug.

Its limits are equally real:

- **Real time only.** A 60-second clip takes about 60 seconds, because playback is the clock. There is no faster-than-real-time mode.
- **Codec support is the browser's, not yours.** A source the browser cannot decode cannot be processed at all, and output format support varies, which is why "MP4 when supported" is the honest label and WebM is the dependable default.
- **Hints, not guarantees.** `videoBitsPerSecond` and the `captureStream` frame rate are requests. Actual bitrate, frame rate, file size, and audio quality vary by browser and machine.
- **Approximate timing,** for the clock reasons described above, and a visible tab is required.
- **Memory pressure.** Holding a source file, decoded frames, a canvas, and growing recorder chunks at once is why sane limits on file size, duration, and source dimensions exist.

Audio deserves a specific warning. Routing source audio into the recorded stream generally involves the Web Audio API or the media element's capture facilities, support differs, and a source with no audio track can produce silence rather than an error. "Include audio, which may be silent if the source has none" is the kind of label that prevents a confused bug report.

### The FFmpeg.wasm route

FFmpeg compiled to WebAssembly, with libass, can burn subtitles with a filter such as:

```bash
ffmpeg -i input.mp4 -vf "subtitles=captions.srt:force_style='FontSize=22,PrimaryColour=&HFFFFFF&,BackColour=&H80000000&,BorderStyle=4,MarginV=28'" -c:a copy -c:v libx264 -crf 20 -preset medium output.mp4
```

That buys deterministic, frame-based timing, real rate control including CRF, stream copy for audio, broad input format support, and, with ASS, a genuinely expressive styling model. It can also run faster or slower than real time depending on the machine, rather than being pinned to playback speed.

The costs are front-loaded. The core is a large download. The multi-threaded build needs `SharedArrayBuffer`, which needs cross-origin isolation headers (`Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy`), which can break other embeds on the page. Fonts must be supplied to the virtual file system or libass falls back to whatever it can find, which may be nothing useful for your script. Memory limits in a browser tab are unforgiving with large inputs, and the whole input typically has to be copied into an in-memory file system. None of this makes FFmpeg.wasm a bad choice; it makes it a considered one, best when format breadth or deterministic encoding is the product, rather than a convenience feature on a tools page.

A third route, WebCodecs with a demuxer and muxer in JavaScript, gives frame-level control with hardware codecs and no real-time constraint. It is also the most code, the most container-format detail, and still uneven across browsers. For a focused utility, it is usually engineering effort spent where users cannot see it.

## Encoding tradeoffs that show up in the captions

Re-encoding is unavoidable in burn-in — the pixels change, so the video stream must be encoded again — and captions are a stress test for an encoder. Text is sharp, high-contrast, and mostly static, then changes completely at a cue boundary. At a low bitrate you will see ringing around letters, a brief smear when a cue appears, and background detail sacrificed to pay for the text.

Practical guidance follows from that. Resolution and bitrate have to be chosen together: 1080p at 500 kbps will generally look worse, captions included, than 720p at the same bitrate, because the encoder has fewer pixels to starve. If the destination is a phone feed, 720p at roughly 1.5 to 2.5 Mbps is often a better default than a nominal 1080p encode that collapses on motion. Frame rate is a similar lever; capturing 24 fps instead of 30 gives each frame more bits at the same bitrate and is imperceptible for talking-head material, while it is a poor trade for sport or screen recordings with fast scrolling.

Expect the output to be larger than the original sometimes, and say so in advance. The source may have been encoded with a better codec, a slower preset, two passes, or a lower effective bitrate than the target you selected. A real-time browser encoder optimizing for speed cannot be expected to beat an offline encode at its own game. Users interpret "the file got bigger" as a bug only if nobody warned them it was possible.

Also verify the result, in code and in the interface. Check that the recorder produced chunks, that the resulting blob has a plausible size and MIME type, and offer playback of the finished file before download. Cue timing errors, silent audio, and a font that rendered far smaller than expected are all obvious in a ten-second review and invisible in a success toast.

## A concrete, limited example

Our [video subtitle burn-in](https://umd.designoasisco.com/tools/video-subtitle-burn-in) tool takes the Canvas and MediaRecorder route, with limits chosen to keep a browser tab reliable rather than to impress anyone. As published, it accepts one browser-decodable local clip of up to 100 MiB and up to 60 seconds, with a source up to 4096 pixels per side and 8.29 megapixels. You load or paste local SRT or WebVTT captions, adjust text size, color, background opacity, and position, scrub the source to preview timed captions, and export a new short video. Maximum resolution can be set to 1080p, 720p, 480p, or 360p; target video bitrate from 500 kbps to 6 Mbps; target frame rate to 24 or 30 fps; output to WebM, or MP4 when the browser supports it; and audio can be included, with the caveat that it may be silent if the source has none.

The published limitations match the architecture discussion above, deliberately. Recording happens in real time and the tab must stay visible. Actual bitrate, frame rate, size, and audio quality vary by browser, and the output may be larger than the original. Captions are rendered permanently into the picture, non-overlapping plain-text cues only, advanced subtitle styling is not imported, and timing is approximate. Processing is local, with no conversion upload or account, and the original file is not modified. JavaScript, Canvas capture, and MediaRecorder are required, so an unsupported codec, an invalid file, memory pressure, or a missing browser API can each prevent processing.

That is a useful shape for a short-clip utility and the wrong shape for captioning a feature film, a lecture archive, or anything needing frame accuracy, multiple languages, or ASS typesetting. For those, use FFmpeg with libass, a dedicated caption editor, or a non-linear editor, and keep soft subtitles unless a distributor specifically requires open captions. If timing needs repair before burn-in, fix it in a subtitle editor or a synchronizer first; shifting cues is cheap in a text file and impossible in pixels. Related utilities sit alongside it in our [video tools collection](https://umd.designoasisco.com/video-tools), and the wider set of browser utilities is indexed on the [free media tools page](https://umd.designoasisco.com/tools).

For context on the project behind the tool: [Universal Media Downloader](https://umd.designoasisco.com/) is Windows-first desktop software for authorized media collection, local libraries, and project organization, and it is in development rather than released. The browser tools do not require an installer or a desktop license, and current availability is stated on the [release updates page](https://umd.designoasisco.com/release-updates) rather than implied here.

## A checklist before you ship your own

- Parse timestamps to integer milliseconds, with tests for comma and full-stop separators, missing hours, and invalid minutes.
- State and enforce a policy for overlaps, empty cues, non-positive durations, and markup.
- Use half-open cue intervals so adjacent cues neither collide nor gap.
- Share one renderer between preview and export, and measure text only after fonts are ready.
- Express size, margins, and position relative to frame height.
- Preserve authored line breaks, then wrap; decide what a too-long word does.
- Label browser-dependent behavior as browser-dependent: formats, bitrate, frame rate, audio.
- Cap duration, file size, and dimensions to what a tab can survive, and explain failures in those terms.
- Never modify the source, and make the permanence of burned-in text explicit.
- Let the user play the finished file before they rely on it.

None of these items is glamorous, which is rather the point. Subtitle burn-in fails in the seams — a punctuation mark, a backgrounded tab, a font that had not loaded, a bitrate that was only a hint. Handle the seams honestly, keep the limits visible, and the simple-looking pipeline at the top of this article becomes something you can actually trust with a sixty-second clip.
