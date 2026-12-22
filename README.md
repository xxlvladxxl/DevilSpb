# GTA VI on an M3 Pro MacBook Pro with VODKA at 720p

[По-русски](README.ru.md) · 22 December 2026 · External HDD

I got through shader preparation and into world loading on an 18 GB M3 Pro. Loading took a long time. Near the end of the run, 11 of the 17 readings I caught were between 29 and 31 FPS with frame generation off. The roughest three consecutive readings were **22.99 → 9.95 → 19.62 FPS**. I ended the session manually.

## What the counter showed

![Rendered FPS from 17 short intervals. Hatched areas have no measurements.](fps.svg)

| VODKA Live Output | Recorded value |
| --- | ---: |
| Rendered frames / time sampled | 469 / 17.47 s |
| Frames divided by time sampled | **26.85 FPS** |
| Median of the 17 readings | 29.99 FPS |
| Lowest and highest interval rates | 9.95–30.39 FPS |
| Frame intervals over 100 ms | 5 |
| Of those, over 250 ms | 2 |

I copied 17 roughly one-second intervals from Live Output. Some readings were missed between refreshes. The numbers cover only those intervals. I couldn’t match them to specific scenes, so sustained gameplay performance is still an open question.

## Configuration

| Component | Setting |
| --- | --- |
| MacBook Pro | Apple M3 Pro, 12 CPU cores, 18 GPU cores, 18 GB unified memory |
| System | macOS 27.3 (26C62) |
| Game and launcher | Game 1.0.2.1, Series S profile, VODKA Launcher 1.0.0 |
| Runtime | CrossOver 26.0 Wine via Rosetta, D3DMetal 4.0 beta 4, Metal 3 |
| Output | 1280 × 720, windowed, 30 FPS cap, VSync pacing on |
| Upscaler | Off (Title TAAU), MetalFX off, frame generation off, HDR off |
| Storage | Game on an external 2 TB exFAT HDD, VODKA cache on the internal SSD |

## What changed after the earlier crash

An earlier run with MetalFX enabled ended with a 15-second GPU wait timeout (`LARP_CARD_WAIT_BOUND_S`). I switched the upscaler to Off (Title TAAU) for this run. VODKA logged a 20-second pause with no new frame at frame 10,370, then rendering resumed. That pause falls outside the samples above.

The DirectStorage cache file grew from 3.36 GB to 9.13 GB during the run. With the cache changing too, one successful retry can’t isolate the effect of MetalFX. I also don’t have a timed HDD load to compare yet.

## Next test

I’ll keep the graphics settings and cache in place, point VODKA at the internal SSD copy, and time the same save from selection to first camera input. For a fair comparison, I’ll repeat that on the HDD and record the same 60-second camera pan on each drive. Has anyone else seen the 15-second GPU wait on M3 Pro with a warm cache?

[17 FPS readings](fps.csv) · [Six separate frame-time summaries](frame-times.csv)

All timestamps are UTC. Frame-time summaries can overlap the FPS readings and are excluded from the FPS calculation. The threshold counts are cumulative.
