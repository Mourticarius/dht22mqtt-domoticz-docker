# Repository guidance

- This is a single-container Python app, not a package/workspace. Runtime entrypoint is `dht22mqtt.py`; `gpiomapping.py` maps the `pin` environment value to CircuitPython `board.D*` GPIO aliases. Sensor access needs Raspberry Pi GPIO device access (`/dev/gpiomem`).
- `dht22mqtt.py` initializes hardware/MQTT and enters an infinite polling loop at module import; avoid importing it in tooling or tests that should not start the service.
- Runtime dependencies are pinned in `requirements.txt` and installed by `Dockerfile` (Python 3.9.5 Alpine). CI uses Python 3.13 for lint only; match its check with `python -m pip install flake8` then `flake8 . --max-line-length=150`. There is no test suite configured.
- Verify container builds with `docker buildx build --platform linux/arm/v7,linux/arm64 .` (QEMU/Buildx required for cross-platform builds). Release workflows push the `mourticarius/dht22mqtt-domoticz` image.
- Treat `docker-compose.yml` cautiously: it still references the upstream `hvalev/dht22mqtt-homeassistant` image and has upstream-style settings; it does not build or run this repository's image as written. The README and Dockerfile/CI describe this repository's image and runtime.
- Répond toujours en français à l'utilisateur
