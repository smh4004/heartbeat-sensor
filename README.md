# Heartbeat Sensor

A handheld-style heartbeat sensor and thermal sight for your phone's browser.

- **Pulse radar:** the back camera and an on-device detector (COCO-SSD) find people and animals, estimate their distance from their size in the frame, and the phone's motion sensors keep each contact pinned in place as you turn. Solid blips are in sight now; hollow ones are where someone was last seen. Pulses speed up when someone is within 3 m.
- **ZOOM:** uses the 3× telephoto lens on Pro iPhones (1×/3×/6×), or a digital 2×/3× crop on other phones, for longer range. In radar mode it also scans the frame in overlapping quarters to catch far-off people.
- **CAL + ground ranging:** stand someone a known distance away and press CAL; it learns your lens angle and how high you hold the phone. Distances then blend body size with where feet meet the floor (using phone tilt).
- **SONAR:** the speaker plays a near-silent 19.5 kHz tone and the mic listens for Doppler shifts from movement within about 1–3 m, in every direction, including through paper and curtains. It shows approaching or moving away, but not direction. Dogs can hear it.
- **IR (thermal-style vision):** an on-device segmentation model (MediaPipe DeepLab v3) outlines people and animals so they glow hot, with white-hot, ironbow and black-hot palettes and range-tagged target brackets. Phone cameras can't sense heat, so the glow comes from body detection, not temperature.

Open https://smh4004.github.io/heartbeat-sensor/ in Safari or Chrome, press **PWR**, and allow camera and motion access. Use Share > Add to Home Screen to install it as an app.

It only sees what the camera can see. It can't see through walls.
