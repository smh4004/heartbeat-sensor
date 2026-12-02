# Heartbeat Sensor

A handheld-style heartbeat sensor and thermal sight for your phone's browser.

- **Pulse radar:** the back camera and an on-device detector (COCO-SSD) find people and animals, estimate their distance from their size in the frame, and the phone's motion sensors keep each contact pinned in place as you turn. Solid blips are in sight now; hollow ones are where someone was last seen. Pulses speed up when someone is within 3 m.
- **IR (thermal-style vision):** an on-device segmentation model (MediaPipe DeepLab v3) outlines people and animals so they glow hot, with white-hot, ironbow and black-hot palettes and range-tagged target brackets. Phone cameras can't sense heat, so the glow comes from body detection, not temperature.

Open https://smh4004.github.io/heartbeat-sensor/ in Safari or Chrome, press **PWR**, and allow camera and motion access. Use Share > Add to Home Screen to install it as an app.

It only sees what the camera can see. It can't see through walls.
