# NameItHearIt – downloads

NameItHearIt is an instrument plug-in for the Mac. You type what you want to hear
("synth bass like in Superstition by Stevie Wonder"), or give it a song, and it builds that sound ready to play.

**[Download the latest version](https://github.com/AlexanderSlavchev/nameithearit-releases/releases/latest)**

| System | File | Needs |
| --- | --- | --- |
| Mac | `NameItHearIt-<version>.pkg` | macOS 11 or later, Apple Silicon |

The installer is signed and notarized. Close your DAW before installing a new version.

## Recorded instruments (optional, about 5 GB)

The Sampler engine plays recordings of real instruments. They come as three more installers on the same
release page; install any or all of them the same way, in any order:

| File | What is in it |
| --- | --- |
| `NameItHearIt-Samples-1-Pianos.pkg` | Grand piano, electric piano, upright piano, trumpet, trombone |
| `NameItHearIt-Samples-2-Orchestra.pkg` | Orchestra (strings, brass, woodwinds, choir, percussion, harp, organ), saxophones, erhu, steel drum |
| `NameItHearIt-Samples-3-Band.pkg` | Electric, acoustic and nylon guitars, bass guitar, drum kit |

Without them the plug-in still works and builds every sound by synthesis.

These libraries are the work of others, passed on under their own licences. Each keeps its licence and readme
files. Of VSCO 2 only the recordings the plug-in uses are included, and two small instrument files
(`nihi_*.sfz`) are added to Shinyguitar:

- Salamander Grand Piano V3 by Alexander Holm, CC BY 3.0
- jRhodes3d by Jeff Learman, CC BY 4.0
- VSCO 2 Community Edition, Versilian Studios, CC0
- Sonatina Symphonic Orchestra by Mattias Westlund, CC Sampling Plus 1.0
- MTG Solo Saxophones, Music Technology Group UPF, CC BY 4.0
- MuldjordKit by Lars Muldjord (DrumGizmo), CC BY 4.0
- Shinyguitar, Emilyguitar, Growlybass and Black And Green Guitars by Karoryfer Samples, CC0
- Spanish Classical Guitar and Tenor Saxophone by FreePats, CC0
- Aliexpress Erhu and the steel drum from sfzinstruments, CC0 / public domain

Sounds are designed by Claude, so the plug-in needs your own Anthropic API key (Settings, inside the plug-in).
Building a drum kit from a song works without a key.

The installer includes the htdemucs model (Meta, MIT licence) as converted for
[demucs.cpp](https://github.com/sevagh/demucs.cpp). The plug-in is built with JUCE and sfizz.
