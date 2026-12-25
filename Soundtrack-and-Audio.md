# Soundtrack and audio settings

[Wiki home](Home) · [Version notes](Versions-and-Sources)

## Default ambient soundtrack

The default soundtrack now consists of six original 150-second instrumental pieces (15 minutes in total) created for City Evolution with OpenAI Sound. The music is arranged for extended city-building sessions rather than loud, foreground listening.

| Track | Mood | Length |
|---|---|---:|
| A City Breathing | Calm, warm pads, soft piano and atmospheric texture | 2:30 |
| First Light | Serene and spacious | 2:30 |
| Winter Horizon | Slow and contemplative | 2:30 |
| River Windows | Quiet, spacious reflections | 2:30 |
| The Last Tram | A gentle evening pulse | 2:30 |
| Gardens Above the City | Airy layers over a slow swell | 2:30 |

The new tracks are stereo 48 kHz Ogg Vorbis. Their measured integrated loudness is around −24 to −25 LUFS, with true peaks well below clipping and gentle opening and closing fades. The original game tracks were also remastered to approximately −24 LUFS, keeping their original artists and music.

## Music controls

Open **Settings** from the main menu. Background Music toggles playback; its minus and plus buttons change the music volume independently of sound effects. The left and right arrows switch tracks.

## Preview 38 Hotfix 2 audio balance

Ordinary effects are 7% quieter than Hotfix 1 at the same SoundFX setting (83.7% of their pre-Preview 38 gain). Every successful manual building and route placement, including City Parks and water placement, uses the shared construction cue rather than depending on individual building sounds. Music gains are 10% higher than in Preview 38 (about 0.83 dB). New installations start with Music at 80% and SoundFX at 100%. Existing settings are preserved; if your SoundFX slider is still at 80%, raise it to 100% to hear the full restored effects. Rain and storms retain their relative emphasis and gentle fade.

Both soundtracks use the same music mapping. Recordings are unchanged. Smooth linked-channel peak protection compresses loud overlapping samples without a persistent volume reduction. Each control can still be reduced to zero for silence.

## Choosing a soundtrack

In **Settings**, click **Soundtrack** to alternate between **Default** (City Evolution ambient music) and **Classic** (the remastered LinCity-NG tracks by Robert van Herk and Pronobozo). Select **Ok** to return. The choice is saved in game preferences and applies across cities. Playback changes immediately if music is enabled. Changing playlists preserves mute and volume.

## Troubleshooting

- Review both music and sound-effects volume controls; the controls are independent.
- If audio is unavailable, check whether the operating system has a working playback device and restart the game. The simulation remains usable without audio.
- If a track sounds distorted or cuts out, report the game version, track name, operating system and audio device in [GitHub Issues](https://github.com/Levan7/city-evolution/issues).

The playlist files and audio decoding are validated during release preparation. Listening impressions and playback behavior on individual devices may vary.
