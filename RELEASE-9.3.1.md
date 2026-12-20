# Vicky 9.3.1

Shared release candidate for Davanod/Moon (Raspberry Pi 5) and Montpellier/Orin (NVIDIA Jetson).

## Changes

- Shared configuration of 17 RSS sources, including Greek, Japanese and Spanish news.
- Offline CTranslate2 translation of Greek, Japanese and Spanish via English to French or German; skip headlines when the first translation cannot be produced.
- Translation diagnostics in the automatic and button-triggered news bulletins.
- Translation model installer includes el-en, ja-en and es-en; CPU PyTorch is used for model conversion when needed, not for CTranslate2 runtime inference.
- Retains the V9.1.3 news behavior: eight messages every ten minutes, source abbreviations and source diversification.

## Deployment and verification

Keep local `config.py`, `.vicky-site`, credentials, translation models and Python environments separate on each host. Do not copy site-specific MQTT/AWTRIX settings from another host. Victron ESS is used in Davanod only.

Test the checkout on each host before switching active services. A clean checkout needs a local `config.py`; for isolated tests, copy `config.example.py` to `config.py`. Run `python -m pytest -q` using the host's appropriate Python environment and verify the actual translation models. Never start the live service with the example configuration.

This branch is a release candidate until validation on both hosts is complete.
