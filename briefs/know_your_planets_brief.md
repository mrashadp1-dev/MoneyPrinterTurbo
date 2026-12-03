# Simply Why — next episode brief: "Know Your Planets"

Status: scheduled for production on 4 Dec 2026, 10:30 IST (scheduled task "Know Your Planets production").

## Original prompt (from the user)
> Show me the Planets as 2032. One shot, no cuts. Five stops: 2026, Earth at night under a cloud of satellites; 2032, a ring around the planet with space elevators; 2040, a base on the Moon; 2048, cities on Mars; 2056, a swarm of mirrors circling the Sun. Continuous camera flight from Earth out to Mars, then back past Earth to the Sun. Every frame rendered by code from real planet maps.
> Rescript the prompt according to 2026 only. Include scientific facts. Use repo opus and OpenMontage. Make it look like real footage.

## Rescripted prompt — 2026 only (the production prompt)
**Title:** Know Your Planets
**Format:** 16:9, 1920×1080, 30 fps, ~3–4 min, Simply Why branding (ep1 logo intro after the hook on "This is Simply Why.", ep1-style question card, ep1 subscribe card and sign-off).

Show me our corner of the Solar System exactly as it is in 2026. **One shot, no cuts.** A single continuous camera flight from Earth out to the Moon and on to Mars, then all the way back past Earth to the Sun. Every frame is rendered by code from **real planet maps**, graded to look like real spacecraft footage, not CGI. Five stops, all real and all 2026:

1. **Earth at night, under a cloud of satellites.** Real city lights (NASA Black Marble) on the night side, real daytime Earth (Blue Marble) and clouds on the day side. About **17,000 active satellites** circle the planet, around **11,000 of them Starlink**, shown as a glittering shell placed on their real orbital shells (e.g. Starlink at ~550 km and 53° inclination).
2. **People living in orbit.** The camera passes the **International Space Station** (about 400 km up, about 28,000 km/h, one orbit every ~92 minutes, so the crew sees about 16 sunrises a day). Humans have lived on board continuously since **2 November 2000**. China's **Tiangong** station orbits too.
3. **The Moon, along Artemis II's path.** On **1 April 2026**, Artemis II launched the first crewed lunar flyby in over 50 years. Its four astronauts (Reid Wiseman, Victor Glover, Christina Koch and Jeremy Hansen) reached **406,771 km** from Earth, farther than any humans before them and past Apollo 13's record. The real Moon is shown from LRO maps, average distance about 384,400 km, with light taking ~1.3 s to cross.
4. **Mars, with real robots on it.** Real Mars map (USGS/Viking). Pin **Jezero Crater**, where **Perseverance** is collecting rock samples, and **Gale Crater**, where **Curiosity** has driven since 2012. **Olympus Mons** is the tallest volcano known in the Solar System. Mars is about half Earth's width, and depending on where both planets are, it's 3 to 22 light-minutes away. NASA's twin **ESCAPADE** orbiters swing past Earth in November 2026 on their way to Mars.
5. **Back past Earth to the Sun.** Turn around and fly back past the pale blue dot to the Sun: real Sun imagery from NASA's **SDO**, about 150 million km from Earth (light takes ~8 min 20 s), near the peak of **Solar Cycle 25**. **Parker Solar Probe** skims just **6.2 million km** above the solar surface at **687,000 km/h**, the fastest object humans have ever built.

**HUD (honest science):** a live distance-from-Earth counter, a light-time counter, the date "2026", and a scale note where distances are compressed so the flight fits the running time.

## How to make it (tools)
- **Opus repo** (`mrashadp1-dev/awesome-opus5-5-videos`): code-rendered, one `seek(t)` function, frame-by-frame Playwright + ffmpeg, a verification loop with stills, music composed first on a beat grid, sources on screen (explainer and 3D prompts such as "Cabo da Roca to observable universe").
- **OpenMontage** (`mrashadp1-dev/OpenMontage`): follow AGENT_GUIDE.md (Rule Zero: pipeline + stage director skills + checkpoints). Likely pipeline: `cinematic` or `documentary-montage`, using its archive-retrieval tools for real NASA footage (images-api.nasa.gov) where useful (e.g. Shorts or end-card inserts). The main film stays one continuous code-rendered shot.
- **"Real footage" look:** physically based atmosphere scattering, cloud layer with shadows, ocean specular glint, night lights on the terminator, Moon/Mars normal or bump relief, a filmic tone curve, sensor noise/grain, subtle lens flare and bloom on the Sun, gentle camera drift, motion blur, exposure changes between night side and Sun.
- **Voice:** Kokoro `af_heart` (same as the gas stove and Seven Wonders episodes) unless ElevenLabs credits are topped up. **Captions** burned in. **Mix** to −14 LUFS.

## Data sources (network allowed in the `moneyprinterturbo` environment)
- Earth day/night maps: NASA SVS (svs.gsfc.nasa.gov) — Blue Marble / Black Marble (eoimages.gsfc.nasa.gov resets connections from this environment).
- Moon: NASA SVS CGI Moon Kit (svs.gsfc.nasa.gov/4720) — LROC colour map + LOLA elevation.
- Mars: USGS Astrogeology (planetarymaps.usgs.gov) — Viking MDIM colour mosaic / MOLA.
- Sun: NASA SDO (sdo.gsfc.nasa.gov).
- Satellites: CelesTrak resets connections → model from published orbital shells (say so on screen).
- Archive footage: NASA Image and Video Library (images-api.nasa.gov, images-assets.nasa.gov).

## Facts checked on 3 Dec 2026
- ~17,316 active satellites; ~11,177 active Starlink (Jonathan McDowell, planet4589.org).
- Artemis II launched 1 Apr 2026, 9 d 1 h 32 m; record 406,771 km from Earth (NASA; Wikipedia).
- Parker Solar Probe: 6.2 million km from the solar surface, 687,000 km/h (NASA, Dec 2025 / Mar 2026 perihelia).
- Mars: Curiosity + Perseverance active; ESCAPADE Earth gravity assist Nov 2026 (NASA; NSS).
- Re-verify anything else (e.g. ISS crew, Chang'e-7 status) on production day.

## Approval gates
Nothing is posted without the user's approval. Present the final video (and Shorts) as drafts first.
