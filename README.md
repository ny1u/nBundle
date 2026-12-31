# nBundle 1.0 · by ny1u

<p align="center">
  <a href="https://github.com/ny1u/nBridge"><img src="images/link-nBridge.svg" alt="nBridge" width="158" height="44"></a>
  <a href="https://github.com/ny1u/nCorpus"><img src="images/link-nCorpus.svg" alt="nCorpus" width="158" height="44"></a>
  <a href="https://github.com/ny1u/nErosion"><img src="images/link-nErosion.svg" alt="nErosion" width="158" height="44"></a>
  <a href="https://github.com/ny1u/nAmp"><img src="images/link-nAmp.svg" alt="nAmp" width="158" height="44"></a>
</p>

![nBundle 1.0](images/nBundle-1.0.png)

Four free, open-source VST3 plug-ins by ny1u. Capture audio, play resonators, add noise and drive an amp with a consistent set of controls across DAWs.

[Русский](README.ru.md) · [GitHub Release](https://github.com/ny1u/nBundle/releases/tag/v1.0.0)

[Windows EXE](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-Windows-Installers.zip) · [Windows manual](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-Windows-Manual.zip) · [Mac PKG](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-macOS-AppleSilicon-Installers.zip) · [Mac manual](https://github.com/ny1u/nBundle/releases/download/v1.0.0/nBundle-1.0-macOS-AppleSilicon-Manual.zip)

Inside each ZIP are four separate downloads. Pick the plug-ins you need. For nBridge AU choose the PKG.

## nBridge 1.0

Route system audio or a single application into your DAW. Choose a device or app, start capture and set Input Gain with the meter. Route the plug-in output to a recording track to keep a take. Media Tools can import supported links and convert local video to MP3 at 128, 192, 256 or 320 kbps.

[GitHub](https://github.com/ny1u/nBridge) · [Release 1.0](https://github.com/ny1u/nBridge/releases/tag/v1.0.0)

<img src="images/nBridge.png" width="320" alt="nBridge">


## nCorpus 1.0

Give a short hit the ring of a plate, a string or a pipe. Seven resonators respond to the input signal. Choose Beam, Marimba, String, Membrane, Plate, Pipe or Tube. Set the pitch with Tune and the length of the tail with Decay. Blend the attack back in with Dry/Wet or play the resonance from MIDI.

[GitHub](https://github.com/ny1u/nCorpus) · [Release 1.0](https://github.com/ny1u/nCorpus/releases/tag/v1.0.0)

<img src="images/nCorpus.png" width="480" alt="nCorpus">


## nErosion 1.0

Add grain to a sound, from a soft rustle to a digital rasp. A modulated short delay changes the texture of the input. Drag horizontally on the XY pad for frequency and vertically for Amount. Noise Blend moves from a sine wave to noise. Stereo varies the modulation between channels.

[GitHub](https://github.com/ny1u/nErosion) · [Release 1.0](https://github.com/ny1u/nErosion/releases/tag/v1.0.0)

<img src="images/nErosion.png" width="480" alt="nErosion">


## nAmp 1.0

Shape clean tones, saturation and distortion with seven amp models. Choose Clean, Boost, Blues, Rock, Lead, Heavy or Bass. Balance Gain and Volume, then adjust the three-band EQ and Presence. Dual processes the channels separately. Use Dry/Wet to bring the original attack back.

[GitHub](https://github.com/ny1u/nAmp) · [Release 1.0](https://github.com/ny1u/nAmp/releases/tag/v1.0)

<img src="images/nAmp.png" width="480" alt="nAmp">


## Installation

Windows 10 2004+ or 11 x64 with a 64-bit VST3 host. Apple Silicon with a native host and macOS 14+ for all four. The three effects run on macOS 12+. No Intel Mac build.

1. Quit your DAW. Back up projects and previous versions outside scan folders.
2. Choose one method. Run the EXE or PKG, or extract the manual ZIP and copy the whole .vst3 folder to C:\Program Files\Common Files\VST3 on Windows or ~/Library/Audio/Plug-Ins/VST3 on Mac.
3. For Logic use the AU from the PKG. Manual archives include AU where provided. Copy .component to ~/Library/Audio/Plug-Ins/Components. Restart the host and rescan.

Windows installers are unsigned. Mac plug-ins use ad hoc signing. Packages are unsigned and not notarized. Gatekeeper may block installation. Verify the SHA-256 checksum and keep system protections enabled.

Start capture with monitoring off to prevent feedback. App capture is experimental on Windows 10. Keep backups before replacing nBridge 1.1.0 previews.

## ny1u

[Telegram](https://t.me/ny1u2007) · [GitHub](https://github.com/ny1u) · [YouTube](https://youtube.com/@ny1u) · [SoundCloud](https://soundcloud.com/ny1u)

Each plug-in’s original code uses AGPL-3.0-only. See each project for its license and dependency notices. The last three effects draw inspiration from Ableton Live. Independent work without affiliation to Ableton or Softube. Sound and behaviour may differ.


For nBridge Media Tools use Windows 10 22H2 or later. Original nBridge logo by ny1u. Updated Mac credits and license texts accompany the PKG in nBundle-1.0-Notices.zip.
