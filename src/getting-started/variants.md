# Variants

TeamSBC variants have different approaches to maintaining devices. Each variant has its own maintenance instructions and image types. Currently we only offer the `makalu` variant. All variants use the cohesive linux model which updates the entire system as a single thing instead of updating separate packages thus any machine booted on a specific version is running the exact same image. Separate applications can be layered on top (`sysexts`) and are updated together with the system image.

## Makalu

Makalu is currently the only TeamSBC variant. It is set up for manual administration, meaning you SSH into it to configure the system, manage extensions, etc. This makes it the closest to what you're *probably* used to if you are coming from a package based distribution.
