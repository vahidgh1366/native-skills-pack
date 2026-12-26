# Subtitle Craft for Persian Video

- Subtitles translate dialogue; captions also describe sound. Choose deliberately per audience.
- Cues run about 1-7 seconds, readable at roughly 20 characters per second, at most two lines.
- Break lines at phrase boundaries; Persian breaks respect ZWNJ and bidi punctuation so words do not visually reorder.
- Human-review machine transcription; names, numbers and technical terms are checked against the audio.
- Sidecar files (SRT/WebVTT) by default, named per language; burned-in only when the platform requires it, with an embedded Persian font, outline and safe-area check.
- QC on a phone at feed size: sync drift, line length and readability decide, not the desktop preview.
