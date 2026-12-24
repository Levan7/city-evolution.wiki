# Soundtrack and audio settings

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## Preview 36 ambient soundtrack

The default soundtrack now consists of three original 150-second instrumental pieces created for City Evolution with OpenAI Sound. The music is arranged for extended city-building sessions rather than loud, foreground listening.

| Track | Mood | Length |
|---|---|---:|
| A City Breathing | Calm, warm pads, soft piano and atmospheric texture | 2:30 |
| First Light | Serene and spacious | 2:30 |
| Winter Horizon | Slow and contemplative | 2:30 |

The new tracks are stereo 48 kHz Ogg Vorbis. Their measured integrated loudness is around −24 to −25 LUFS, with true peaks well below clipping and gentle opening and closing fades. The original game tracks were also remastered to approximately −24 LUFS, keeping their original artists and music.

## Music controls

Open **Settings** from the main menu. Background Music toggles playback; its minus and plus buttons change the music volume independently of sound effects. The left and right arrows switch tracks.

## Classic soundtrack

To listen to the remastered LinCity-NG tracks instead, close the game, locate the game's configuration file and change the music theme setting to:

```xml
<musicTheme>classic</musicTheme>
```

Restart the game. Use `default` to return to the ambient soundtrack. Back up the configuration before editing it. The classic music retains Robert van Herk's and Pronobozo's original artist credits; the original project acknowledgments remain in **About / Credits → Upstream credits**.

## Troubleshooting

- Review both music and sound-effects volume controls; the controls are independent.
- If audio is unavailable, check whether the operating system has a working playback device and restart the game. The simulation remains usable without audio.
- If a track sounds distorted or cuts out, report the game version, track name, operating system and audio device in [GitHub Issues](https://github.com/Levan7/city-evolution/issues).

The playlist files and audio decoding are validated during release preparation. Listening impressions and playback behavior on individual devices may vary.
