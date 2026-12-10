---
title: "Web Audio peaks in an audio waveform generator"
emoji: "🎧"
type: "tech"
topics: ["webaudio", "javascript", "typescript", "svg"]
published: true
---
Building an audio waveform generator looks deceptively simple: decode a file, reduce millions of samples to a few hundred peaks, and draw bars. The interesting engineering is in the reductions. Sample rate, bucket boundaries, stereo handling, normalization, worker boundaries, and export geometry all change what the user sees. This article explains a browser implementation using Web Audio, a background worker, SVG geometry, and Canvas rasterization, with enough detail to reproduce the algorithm and enough caution to avoid calling the result a measurement instrument.

Disclosure: the implementation described is ours at Universal Media Downloader. The code fragments below are simplified explanatory versions of the peaks algorithm, not a claim that every production guard and user-interface state fits in one article.

## The problem: millions of samples, hundreds of marks

A three-minute stereo recording at 48 kHz contains 8,640,000 sample frames and twice as many channel samples. A publishing image might contain 256 bars. The reduction ratio is therefore enormous. We are not trying to preserve the signal. We are trying to preserve a useful visual envelope: where peaks occur and how their maxima compare within a selected interval.

That goal suggests a peak bucket rather than decimation. Taking every Nth sample is fast but unstable; a transient can vanish simply because the stride missed it. Averaging absolute values gives a smoother energy-like view, but short attacks become less visible. Maximum absolute amplitude per bucket is predictable, familiar from audio editors, and easy to explain to users.

It also has known failure modes. One click can dominate a bucket and, after normalization, the whole image. Peak height is not perceived loudness. Frequency content disappears. Those are not bugs to hide in marketing copy; they are properties of the chosen statistic. A waveform image is an envelope, not a spectrogram, loudness meter, beat detector, or forensic view.

## Decode first, then work on an editing timeline

The browser is the decoder. Web Audio accepts the selected local file and produces an `AudioBuffer`, subject to the codecs available on that device and browser. Our tool accepts mono or stereo browser-decodable audio up to ten minutes, limits WAV to 100 MiB, and limits other formats to 20 MiB. Those limits are product guards, not Web Audio guarantees. A compressed file can still expand into a large amount of memory.

For waveform analysis, the file is decoded to a 22.05 kHz editing timeline. That is a deliberate trade-off. We do not need a 96 kHz master to find the maximum in a bucket that may span a substantial fraction of a second, and a lower timeline reduces memory and scan time. Resampling can change individual sample peaks, however. This is one reason the output should be described as visual design rather than sample-accurate analysis.

An `OfflineAudioContext` is the natural API when you need a specified sample rate without playing the file:

```ts
const context = new OfflineAudioContext(2, 22050, 22050);
const buffer = await context.decodeAudioData(await file.arrayBuffer());
```

In real code, channel count and length handling need care, and `decodeAudioData` may reject unsupported or corrupt input. Treat decoder support as runtime capability, not as a file-extension promise. MP3, WAV, and M4A are common cases, but the browser decides.

### Selection before reduction

Start and end times should be converted to sample indices once, clamped to the buffer, and validated. Doing selection before bucketing matters. If you bucket the whole file and then crop the image, the bucket width and normalization are wrong for the excerpt. A user who selects a quiet introduction expects that introduction to fill the design, not to inherit the scale of a chorus ten seconds later.

Use half-open intervals internally: `[startSample, endSample)`. It makes lengths and boundaries easier to reason about. If the selection is empty, return a user-facing error rather than producing an array of zeros that looks like silence.

## An audio waveform generator peaks algorithm

Let `n` be the number of selected frames and `b` the requested bucket count. Our generator uses 128 to 1024 time buckets, or fewer if the selection contains fewer samples. The effective count is therefore:

```ts
const buckets = Math.max(1, Math.min(requested, frameCount));
```

Bucket boundaries should be computed from ratios rather than by repeatedly adding a rounded width. Repeated rounding accumulates drift and can leave the final bucket oddly large or empty.

```ts
function peakBuckets(channels: Float32Array[], start: number, end: number, requested: number) {
  const frames = end - start;
  const count = Math.max(1, Math.min(requested, frames));
  const peaks = new Float32Array(count);

  for (let bucket = 0; bucket < count; bucket++) {
    const from = start + Math.floor((bucket * frames) / count);
    const to = start + Math.floor(((bucket + 1) * frames) / count);
    let peak = 0;
    for (let i = from; i < Math.max(to, from + 1); i++) {
      for (const channel of channels) {
        const value = Math.abs(channel[i]);
        if (value > peak) peak = value;
      }
    }
    peaks[bucket] = peak;
  }
  return peaks;
}
```

The production version needs bounds checks and a clear policy for non-finite samples, but the core is that small. Complexity is linear in selected samples times channels. Memory for the result is trivial. The expensive objects are the decoded buffers, which is why limits and cleanup matter more than micro-optimizing the inner loop.

### Why maximum across channels?

For stereo, we use the larger peak across channels instead of averaging. Averaging can make a hard-panned transient look smaller than a centered signal and can hide a problem in one channel. Summing would introduce phase questions and could exceed the expected range. Maximum is easy to document: the bar shows the largest absolute sample found in either channel during that interval.

The trade-off is that stereo information disappears. A left-only guitar and a right-only answer vocal may produce one combined envelope. That is acceptable for cover art and unacceptable for channel diagnostics. If a user needs to inspect channels, a separate [audio channel splitter](https://umd.designoasisco.com/tools/audio-channel-splitter) or an editor is the right route.

## Normalization is a presentation choice

After peaks are computed, visual normalization scales the largest peak to the available height:

```ts
const maximum = Math.max(...peaks);
const scale = maximum > 0 ? 1 / maximum : 0;
```

For large arrays, a loop avoids argument-spread limits, although 1024 buckets is small. Silence must remain silence. Do not invent a decorative waveform when the maximum is zero; a flat or minimal baseline is the honest result.

Normalization makes quiet recordings visible, but it destroys absolute comparison between images. Two exports can have the same tallest bar even if one recording was far quieter. It also amplifies the visual effect of a single click. A more analytical product might offer fixed full-scale rendering, percentile scaling, or RMS. Each option adds interface complexity and another explanation. For a design tool, predictable peak normalization plus clear documentation is defensible.

Minimum bar height is another presentation decision. A tiny nonzero peak may need a visible mark, while true silence should not be given false energy. Keep that rule in the renderer, not in the peaks array. The data should remain data; the drawing can decide how to show it.

## Moving the scan to a worker

Decoding is asynchronous, but scanning typed arrays on the main thread can still block input and animation. A same-origin background worker keeps the interface responsive and gives cancellation a clean boundary. The selected samples are passed to the worker, peaks are returned, and unfinished results can be discarded when the user stops analysis.

Transferable `ArrayBuffer` objects avoid copying when ownership can move. That word, ownership, is important. After transfer, the sending side can no longer use the buffer. If the interface needs the samples again for a different detail level, either keep a copy, transfer back, or design the worker to own the decoded selection for the session. Performance work that ignores lifecycle becomes a source of empty-array bugs.

A useful message protocol is explicit:

```ts
type Request = {
  id: number;
  channels: Float32Array[];
  startSample: number;
  endSample: number;
  buckets: number;
};

type Response =
  | { id: number; ok: true; peaks: Float32Array }
  | { id: number; ok: false; error: string };
```

The numeric id prevents a slow earlier job from replacing a newer selection. Cancellation in a worker is often cooperative or achieved by terminating and recreating the worker. Either way, the user interface should ignore stale responses.

Browser-native decoding may take additional time to release memory after cancellation. Saying "stopped" should mean the application discarded the result and released its references, not that every internal browser allocation vanished instantly.

## SVG as the canonical geometry

Our image is generated as SVG geometry. PNG export rasterizes that geometry with Canvas. This order is useful. Bars, outlines, and filled silhouettes can be described once, previewed crisply, downloaded as vector shapes, and rasterized at the requested size.

Rounded bars are rectangles centered on a horizontal axis. An outline is a mirrored path through upper and lower peak envelopes. A filled silhouette closes that path. In each case, the x coordinate comes from bucket index and the y coordinate from normalized peak height.

```ts
const x = padding + (index + 0.5) * step;
const half = Math.max(minimum, peak * scale * availableHalfHeight);
const y = centerY - half;
const height = half * 2;
```

Aspect ratio should not change the peaks. Square, wide, portrait, and banner exports are layout choices. Detail, however, does change the reduction. A banner with 1024 narrow bars may look rich on a desktop and muddy in a thumbnail. Let the user choose, but make the preview honest.

Escape user-controlled text if your SVG includes titles or labels. Colors should be validated rather than interpolated blindly. A generated file is still a file; treating SVG as harmless string concatenation is how small tools acquire injection bugs.

### Transparency and Canvas export

Transparent export is easiest when background is a separate layer. Omit the background rectangle for SVG, and do not paint it before drawing the image to Canvas for PNG. Test the result over both light and dark surfaces. A white waveform on transparency is valid data and an invisible surprise in many viewers.

Canvas size limits vary by browser and device. A requested raster that works on a desktop may fail on a phone. Handle a null blob from `toBlob`, revoke object URLs, and avoid keeping every preview alive. The original audio is not changed, and metadata and embedded artwork are not copied into the image.

## Privacy architecture

The [audio waveform generator](https://umd.designoasisco.com/tools/audio-waveform-generator) does not upload the audio, filename, or generated image. The file is decoded on the device, selected samples go to a same-origin worker, and downloads are created in the browser. That architecture is simple enough to explain and audit at the network level.

Local processing does not remove all risk. The user still loads application code from a site, browser extensions may observe pages, and the exported image can be shared carelessly. But it avoids a server retention policy for unreleased music, private interviews, and voice memos. For small media utilities, not collecting the file is often the strongest privacy feature available.

The same principle runs through our [89 browser utilities](https://umd.designoasisco.com/tools): inspect, convert, and prepare local media without an account or required upload where the browser can do the work. Not every media job belongs in a browser, but a peaks reduction certainly does.

## Testing the reduction

Test the algorithm with synthetic arrays before testing with songs. Songs are good demonstrations and poor assertions.

Useful cases include:

- All zeros produce all zero peaks.
- A single impulse appears in exactly the expected bucket.
- Negative and positive samples with the same magnitude produce the same peak.
- A louder right channel wins over a quieter left channel.
- A selection shorter than the requested bucket count reduces the count.
- Bucket boundaries cover the selection without gaps.
- A click at the final selected frame is not lost to an off-by-one error.
- Normalization of silence does not divide by zero.

Then add integration tests for decoder failure, oversized files, unsupported channel counts, stale worker responses, transparent export, and PNG creation. Visual regression tests can catch a renderer change, but they should not be the only evidence that the peaks are correct.

Property-based thinking helps. Every peak must be finite and non-negative. The maximum bucket peak must equal the maximum absolute selected sample, subject to the decoded timeline. Increasing bucket count should not invent a peak larger than the source maximum. Those invariants are more valuable than a snapshot of one MP3.

## Performance notes that actually matter

The inner loop is linear and typed arrays are fast. The larger costs are file reading, decoding, memory pressure, and rendering a large PNG. Avoid decoding again when only color changes. Avoid rescanning when only aspect ratio changes. Rescan when selection or bucket count changes.

Cache keys should reflect that separation. Peaks depend on source identity, selection, and bucket count. Geometry depends on peaks, style, dimensions, and colors. If a color picker triggers audio analysis, the state model is wrong.

Also be careful with progress indicators. A worker can report coarse progress, but posting a message for every bucket may cost more than it saves. For the file limits here, a clear busy state and cancellation are usually enough. Measure on a low-end phone before adding complexity.

## Limits worth documenting

Users deserve the limits in plain language. The image is still, not animated or synchronized to playback. It contains no playable audio. Resampling and peak summarization make it unsuitable for forensic measurement. Large compressed recordings may exceed device memory or codec support. A separate [how to create a waveform image from MP3 or WAV in the browser](https://umd.designoasisco.com/guide-audio-waveform-image) can explain the creative choices, while an [audio trimmer](https://umd.designoasisco.com/tools/audio-trimmer) helps prepare an excerpt from a longer source.

Universal Media Downloader is our Windows desktop application for authorized media downloads and library organization, targeting a Saturday, December 12 release, subject to final checks. The browser tool is independent of that schedule. From an engineering perspective, its lesson is modest and useful: choose a statistic you can explain, keep the file local, separate data from geometry, and document what the picture cannot prove.
