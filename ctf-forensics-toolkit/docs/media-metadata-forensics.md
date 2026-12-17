# Media & Metadata Forensics: Deep Commands

Step-by-step commands for **Audio**, **Video**, **Photo**, **Text**, **Metadata**, and **Geolocation** challenges. Complements the [Digital Forensics Notes](./digital-forensics-notes.md) and OSINT workflows.

> ⚠️ Use only on CTF challenges or authorized targets.

---

## 1. Photo / Image

### 1.1 First pass (always)

```bash
file img.jpg
exiftool img.jpg
exiftool -a -u -g1 img.jpg         # every tag, including unknown, grouped
identify -verbose img.jpg          # ImageMagick: dimensions, colorspace, properties
strings -n 6 img.jpg | grep -iE "flag|ctf|\{"
xxd img.jpg | head -5              # confirm magic bytes
binwalk img.jpg
```

### 1.2 GPS and camera metadata

```bash
exiftool -gps:all img.jpg
exiftool -GPSLatitude -GPSLongitude -c "%.6f" img.jpg
exiftool -Make -Model -DateTimeOriginal -Software img.jpg
exiftool -ThumbnailImage -b img.jpg > thumb.jpg      # extract embedded thumbnail
```

> If GPS tags are stripped but a thumbnail survives, the thumbnail may still hold GPS data or show the uncropped original image — extract and check it separately.

### 1.3 Broken or edited headers

```bash
# JPEG starts FF D8 FF, ends FF D9
# PNG starts 89 50 4E 47 0D 0A 1A 0A, ends with IEND chunk
xxd img.jpg | head
xxd img.png | head
pngcheck -v img.png           # validates PNG chunk structure, flags corruption
hexedit img.png               # fix a wrong height/width field (hex edit) to reveal hidden pixel rows — or: bless img.png (GUI)
```

### 1.4 Visual / forensic inspection

```bash
gimp img.png &                                 # inspect Colors > Info > Histogram, each channel separately
convert img.png -channel R -separate r.png     # split into channels for manual review
```

**Error Level Analysis (ELA):** upload to FotoForensics or Forensically (29a.ch) to spot regions that were edited or pasted in.

**Compare two near-identical images:**

```bash
compare a.png b.png diff.png     # ImageMagick: visual diff
cmp -l a.png b.png | wc -l       # byte-level diff count
```

### 1.5 Steganography (images)

```bash
steghide extract -sf img.jpg                        # try empty passphrase first
stegseek img.jpg /usr/share/wordlists/rockyou.txt    # fast steghide cracker
zsteg -a img.png                                     # all LSB methods, PNG/BMP
zsteg -E b1,r,lsb,xy img.png                         # extract one specific channel/order
foremost -i img.jpg -o out/                          # carve embedded files
binwalk -e img.jpg                                   # extract appended/embedded files
outguess -r img.jpg out.txt                          # JPEG stego
stegsolve                                            # GUI: step through bit planes, Data Extract
```

**StegSolve workflow:** open the file → cycle Red/Green/Blue plane 0–7 → try "Random colour map" → if a pattern appears, use File → Save, or Analyse → Data Extract with the right bit/plane/order.

**QR / barcode hidden in an image:**

```bash
zbarimg img.png
```

**Online all-in-one:** Aperi'Solve (runs binwalk, zsteg, exiftool, strings together), StegOnline.

---

## 2. Audio

### 2.1 First pass

```bash
file audio.wav
exiftool audio.mp3
strings audio.wav | grep -iE "flag|ctf"
binwalk audio.wav
steghide extract -sf audio.wav        # works on WAV, sometimes MP3
```

### 2.2 Spectrogram (the most common CTF audio trick)

**Sonic Visualiser (preferred):**
1. Open the file.
2. Layer → Add Spectrogram.
3. Right-click the spectrogram layer → try different colour scales (Green, Sunset) and window sizes (smaller window = sharper text).
4. Zoom into high frequencies (text/images are often hidden above 15–20 kHz).
5. Scroll through the full duration — flags are sometimes visible for only a few seconds.

**Audacity:**
- Track dropdown → Spectrogram
- Analyze → Plot Spectrum for a static frequency view
- Effect → Reverse to check for reversed speech
- Effect → Change Speed/Tempo to check for sped-up or slowed audio
- Check left/right channels separately: Split Stereo Track, mute one

**CLI spectrogram (quick, no GUI):**

```bash
sox audio.wav -n spectrogram -o spec.png
sox audio.wav -n spectrogram -x 3000 -y 1025 -z 100 -o spec_hires.png   # higher resolution
```

### 2.3 Tones and codes

```bash
multimon-ng -t wav -a DTMF audio.wav       # phone keypad tones
multimon-ng -t wav -a MORSE_CW audio.wav   # Morse code (if supported build)
```

Morse by ear/eye: look at the waveform for short/long beeps, or use an online Morse decoder (dcode.fr) after noting the dot/dash pattern.

**SSTV (Slow-Scan TV, image encoded in audio):**

```bash
qsstv            # GUI: File > Open audio, decode live or from file
# or
rx-sstv -f audio.wav
```

### 2.4 Other audio tricks

```bash
exiftool audio.mp3                 # ID3 tags can hide text
strings -n 6 audio.mp3 | less
ffmpeg -i audio.mp3 -vn pcm.wav    # normalize to WAV before further analysis
```

Try password-protected steghide with passwords gathered from earlier clues:

```bash
steghide extract -sf audio.wav -p "guessed_password" .
```

**Song/voice identification:** Shazam or AudD if the audio sounds like a real track (sometimes the flag is the song title/artist).

---

## 3. Video

### 3.1 First pass

```bash
file vid.mp4
exiftool vid.mp4
ffprobe -v quiet -print_format json -show_format -show_streams vid.mp4
strings vid.mp4 | grep -iE "flag|ctf"
binwalk vid.mp4
```

### 3.2 Frame extraction

```bash
ffmpeg -i vid.mp4 -vf fps=1 frame_%04d.png          # 1 frame/sec
ffmpeg -i vid.mp4 -vf fps=10 frame_%04d.png         # denser sampling for a quick flash
ffmpeg -ss 00:00:05 -i vid.mp4 -frames:v 1 single.png   # one frame at a timestamp
```

Then run image analysis (Section 1) on each frame, or batch:

```bash
for f in frame_*.png; do strings -n 6 "$f" | grep -iq flag && echo "$f"; done
```

### 3.3 Audio and subtitle tracks

```bash
ffmpeg -i vid.mp4 -vn -acodec copy audio.aac      # extract audio track
ffmpeg -i vid.mp4 -map 0:s:0 subs.srt             # extract subtitle track (if present)
ffprobe -v error -show_entries stream=index,codec_type -of csv vid.mp4   # list all streams
ffmpeg -i vid.mp4 -map 0:2 -c copy extra_track.mkv   # extract a hidden extra audio/video stream
```

### 3.4 Visual inspection

- Look for signs, screens, reflections (in glass/eyes), license plates, and background text across frames.
- Check for single-frame flashes (a flag shown for 1 frame): extract at high fps and scan quickly.
- Reverse-search key frames the same way as photos (Section 1.4/1.5 if stego is suspected within a frame).

---

## 4. Text Files / Plaintext Stego

```bash
cat -A file.txt                 # show whitespace, tabs ($), line endings
xxd file.txt | head             # check for BOM, zero-width chars, non-ASCII
hexdump -C file.txt | grep -i "e2 80"   # zero-width space/joiner Unicode ranges
```

**Whitespace steganography (SNOW):**

```bash
stegsnow -C file.txt                 # decode (if encrypted: -p "password")
```

**Zero-width character stego:** paste the text into an online zero-width character decoder (search "zero width steganography decoder"), since these characters are invisible but present in the raw bytes.

**Acrostic / pattern:** read the first letter of each line or word; check for an obvious pattern (every 3rd word, last word of each sentence).

**Unicode homoglyphs:** letters that look identical but are different code points.

```bash
python3 -c "print([hex(ord(c)) for c in open('file.txt').read()])"   # inspect code points
```

**Base-N / binary / Morse embedded as text:** identify with `file`, then decode via CyberChef Magic or:

```bash
echo "01100110 01101100 01100001 01100111" | python3 -c "import sys; print(''.join(chr(int(b,2)) for b in sys.stdin.read().split()))"
```

---

## 5. Metadata (Documents, Generic Files)

```bash
exiftool file.ext                        # works across most file types
exiftool -all file.ext                   # force-dump everything, even unusual tags
exiftool -Author -CreateDate -Software -Producer file.pdf
```

**PDF:**

```bash
pdfinfo doc.pdf
pdftotext doc.pdf - | grep -i flag
strings doc.pdf | grep -i flag
pdfimages -all doc.pdf img_       # extract embedded images
qpdf --qdf --object-streams=disable doc.pdf decoded.pdf   # decompress streams for grep
```

**Office (DOCX/XLSX/PPTX are ZIPs):**

```bash
unzip file.docx -d out/
cat out/docProps/core.xml           # author, dates, revision
grep -ri flag out/word/document.xml out/word/comments.xml
olevba file.doc                     # legacy .doc macro extraction
```

**Any file, generic metadata sweep:**

```bash
file file.ext
stat file.ext
md5sum sha256sum file.ext           # compare against known hashes if given
```

---

## 6. Geolocation (GEOINT)

### 6.1 From EXIF

```bash
exiftool -gps:all img.jpg
exiftool -c "%.8f" -GPSLatitude -GPSLongitude img.jpg
```

Paste the coordinates directly into Google Maps to confirm.

### 6.2 From visual clues (no EXIF)

Work top-down: country → region → city → street.

1. **Language/script**: signage language narrows the country/region immediately.
2. **Driving side, road markings, license plates**: confirm the country or region.
3. **Architecture, vegetation, soil colour, utility poles**: narrow the climate zone.
4. **Business names/chains**: search the exact name plus "branch locator" for a list of real addresses.
5. **Crop and zoom** into every sign, poster, and reflection — reverse-search each crop separately, not just the full image.

### 6.3 Reverse image search

Google Lens, Yandex Images (often best for places/faces), Bing Visual Search, TinEye — run all, since result sets differ a lot.

### 6.4 Map confirmation

```text
# No CLI tool for this — use:
# Google Maps / Street View (match the angle exactly)
# Overpass Turbo (overpass-turbo.eu) for structured queries, e.g.:
[out:json];
node["shop"="pharmacy"](around:500, LAT, LON);
out;
```

Overpass Turbo is the fastest way to confirm "business X near feature Y" (e.g. a pharmacy next to a river and a railway line).

Mapillary / KartaView: street-level imagery outside Google's coverage.

SunCalc: input a guessed location and time to check if the shadow direction/length in the photo matches.

### 6.5 Historical imagery

- Google Earth Pro's time slider to see how a location looked on a specific date.
- Wayback Machine for old versions of a business's website (to confirm a since-closed shop matches the photo).

---

## 7. Quick Decision Tree for Media Challenges

1. **What file type?** `file` + `exiftool` first, always.
2. **Photo**: EXIF GPS → if none, read the scene → reverse image search → confirm on map. Also run `steghide` / `zsteg` / `binwalk` in parallel.
3. **Audio**: spectrogram first (Sonic Visualiser), then DTMF/Morse/SSTV, then `steghide` / `strings`.
4. **Video**: extract frames → treat as photos; extract audio track → treat as audio; check subtitle/extra streams.
5. **Text**: check whitespace/zero-width chars → check for encoding (base64/hex/binary) → check acrostic pattern.
6. **Any file with metadata**: `exiftool -a -u -g1` to see absolutely everything, including odd custom tags that sometimes hold the flag directly.
7. **Still stuck**: run `binwalk -e` on the raw file regardless of type — flags are often simply appended after the normal end-of-file marker.
