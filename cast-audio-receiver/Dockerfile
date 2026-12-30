# Home Assistant builds this file, because config.yaml has no image key.
FROM ghcr.io/st4nni/cast-audio-receiver:0.8.1-dev1@sha256:93d7add06604fe1409bf2a5e596d3e2f6a7b5dc1f62754471bf48d2ca5a30256
ADD --checksum=sha256:6f85981a443226cb87265c93e79cd8df5cc243c0a02871989820644c6cd80d4d --chmod=755 \
    https://github.com/St4NNi/cast-audio-receiver-lab/releases/download/v0.8.1-dev3/vibecast-linux-amd64 /usr/local/bin/vibecast
ADD --checksum=sha256:8e7f9117950ca7be898263d9e6517268c838fbe9437f1ded961ef80341034170 \
    https://github.com/St4NNi/cast-audio-receiver-lab/releases/download/v0.8.1-dev3/cast_audio_receiver_lab-0.8.1.dev3-py3-none-any.whl /tmp/
RUN python -m pip install --no-cache-dir --disable-pip-version-check --no-deps --no-index \
      /tmp/cast_audio_receiver_lab-0.8.1.dev3-py3-none-any.whl \
    && rm /tmp/cast_audio_receiver_lab-0.8.1.dev3-py3-none-any.whl \
    && python -m pip check
LABEL io.hass.version="0.8.1-dev3"
