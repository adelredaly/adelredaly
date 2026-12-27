<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="signature-phone-dark.svg">
    <source media="(max-width: 600px)" srcset="signature-phone-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="signature-dark.svg">
    <img src="signature-light.svg" width="100%" alt="Adel Reda, set as a burned-in caption under the waveform of a recording">
  </picture>
</p>

# Small Windows apps that do one job.

Third-year Artificial Intelligence student at Delta University, Egypt. I build desktop tools in Rust and TypeScript, put every release on a real Windows machine before it ships, and publish installers anyone can download.

<img src="record.svg" width="100%" alt="A Record: a thin recorder bar with a timer and a stop button over a preview, a caption burned into the video, a captions panel with three switches, and a timeline">

## A Record

A screen recorder for Windows that stays a thin bar at the top of the screen instead of taking it over. It records the screen with system audio and burns the captions into the MP4, so a demo does not need a second pass in an editor. Stark black and white, one-pixel lines.

I chose the design and I ship it: every build is installed and recorded on real Windows before it goes out. It starts from the open-source [Capptivo](https://github.com/SECHAK-AG/capptivo) recorder, MIT.

[Code](https://github.com/adel2027/a-record) · [Installer](https://github.com/adel2027/a-record/releases/latest)

<table>
<tr>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="whisper-dark.svg">
  <img src="whisper-light.svg" width="100%" alt="A Whisper: a recording bar with a waveform and a timer, and a two-line transcript below it">
</picture>
</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="distraction-dark.svg">
  <img src="distraction-light.svg" width="100%" alt="No Distraction: a cluttered page next to the same page with only the video left, and three switches below">
</picture>
</td>
</tr>
<tr>
<td valign="top">

**A Whisper** — press <kbd>ctrl</kbd> + <kbd>space</kbd> and speak. The text lands where you are typing, and the audio never leaves the laptop.

[Installers](https://github.com/adel2027/a-whisper-updates/releases)

</td>
<td valign="top">

**No Distraction** — a Firefox add-on that hides the page around a video and rounds its corners. No data collected.

[Code](https://github.com/adel2027/no-distraction)

</td>
</tr>
</table>

**Tools** — Tauri, Rust, TypeScript, React, Python, whisper.cpp, FFmpeg.
