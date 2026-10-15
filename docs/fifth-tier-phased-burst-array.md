# Fifth Tier — Phased Burst Array (provisional, not committed to build)

Choir instead of soloist: each cavity still fires femtoseconds; aggregate duty cycle climbs.

## Element counts and costs by aperture (500 GHz, half-wave spacing ~1.1 elements/mm²... actually ~0.9e6 per m² at 500 GHz; ~4e6 per m² at 1 THz)

- 100 m square (10,000 m²): ~1.1e10 elements @ 500 GHz → ~$110B @ $10/element. Timing: 500 ps fiber delay across 100 m, need 1-part-in-500k stability → sub-fs. Not solved; frontier.
- 32 m square (1,000 m²): ~1.1e9 elements @ 500 GHz → ~$11B. 7 m spot @ 300 km (1 mJ, 1 ps). @ 1 THz element count quadruples → ~$44B, 3 m spot.
- Receive-side (UChicago open-room builds) proves mechanical side is commodity; transmit at THz with ps sync is not.
- Pre-distortion (transmit) vs post-correction (receive correlator math): each element fires early/late by exact ps so wavefront converges at altitude.
- At 1550 nm, 32 m aperture, 1 MW/m² → 32 uJ pulse. Mode-locked fiber does this routinely. No trillion-element array. Adaptive-optics-through-300 km turbulence is its own nightmare.

Open: element-count/cost curves by aperture size to be plotted; timing-distribution architecture.
