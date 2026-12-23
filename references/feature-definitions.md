# Audio feature definitions and availability

Checked against API v1.14.0 on December 22, 2026. Values can be null. Do not invent missing values, infer zero, or promise equivalence to Spotify's models.

## Sources

- `essentia`: live analysis of a short preview, typically 30 seconds. Current analysis version is `1.3`: energy, acousticness and speechiness use an audio model that listens to the preview. A few thousand older tracks are still `1.2`, where energy comes from loudness alone, speechiness is a rough proxy and acousticness is null. Do not compare or filter those fields across the two versions with one cutoff. Valence and instrumentalness are null on both.
- `acousticbrainz_archive`: archived full-track community analyses. Valence, acousticness and instrumentalness can be available. Its energy and acousticness are AcousticBrainz's own measures, on a different scale from live values. Key, loudness and tempo confidence are not in the archive: MeloData measures them from a preview the first time the track is requested, and they stay null when there is no preview.
- `status: "unavailable"`: no usable audio source was found. A 200 response can carry this terminal outcome without a features object.

No source supplies all feature fields. Liveness and time signature are null on every row. Individual and bulk results expose source/version information when available; the batch feature response does not currently include those fields. Inspect the actual response shape.

## Feature meanings

| Field | Unit/range | Interpretation |
| --- | --- | --- |
| `bpm` | Beats/minute | Estimated tempo, not limited to 60-200; half/double-time ambiguity is possible |
| `tempo_confidence` | 0-1 or null | Chance the `bpm` is within 4% of the true tempo, not half or double |
| `key` | Text or null | Short notation such as `C`, `Am`, `F#m`, `Bb` |
| `key_confidence` | 0-1 or null | Confidence of key estimation. Null whenever `key` is null |
| `energy` | 0-1 or null | How energetic the track sounds. Scale depends on `analysis_version` and `source`; not Spotify's energy |
| `danceability` | 0-1 | Normalized rhythmic measure; live analysis scales Essentia's underlying measure |
| `valence` | 0-1 or null | Archive-derived musical positivity estimate; unavailable from live analysis |
| `acousticness` | 0-1 or null | How acoustic the track sounds. Null on `1.2` rows |
| `instrumentalness` | 0-1 or null | Archive classifier estimate of instrumental character; unavailable from live analysis |
| `speechiness` | 0-1 or null | How much of the vocal is rapped or spoken rather than sung. Shouted vocals can score high |
| `liveness` | null | Currently unavailable; do not use it to detect concert recordings |
| `loudness` | LUFS, typically negative | Live preview integrated loudness with a fallback estimate; not full-master loudness |
| `time_signature` | null | Not measured yet |

Preview estimates depend on the excerpt available. They are unsuitable for claiming a full-track mastering or compliance measurement. Use the available values for relative comparisons and explain source limitations. See the [live data-source notes](https://melodata.voltenworks.com/docs#data-sources).
