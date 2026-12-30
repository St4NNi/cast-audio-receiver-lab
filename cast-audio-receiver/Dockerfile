# Home Assistant builds this file, because config.yaml has no image key.
FROM ghcr.io/st4nni/cast-audio-receiver:0.8.1-dev1@sha256:93d7add06604fe1409bf2a5e596d3e2f6a7b5dc1f62754471bf48d2ca5a30256
ADD --checksum=sha256:b7ba6666c362bde5e8951df216361f3fe9c8518a773d8929c1277458b2c41dce --chmod=755 \
    https://github.com/St4NNi/cast-audio-receiver-lab/releases/download/v0.8.1-dev2/vibecast-linux-amd64 /usr/local/bin/vibecast
ADD --checksum=sha256:8d529b832ea50f37b441a237418a92b34b87f25bed5c591d1ceeedaff0dff405 \
    https://github.com/St4NNi/cast-audio-receiver-lab/releases/download/v0.8.1-dev2/cast_audio_receiver_lab-0.8.1.dev2-py3-none-any.whl /tmp/
RUN python -m pip install --no-cache-dir --disable-pip-version-check --no-deps --no-index \
      /tmp/cast_audio_receiver_lab-0.8.1.dev2-py3-none-any.whl \
    && rm /tmp/cast_audio_receiver_lab-0.8.1.dev2-py3-none-any.whl \
    && python -m pip check
LABEL io.hass.version="0.8.1-dev2"
