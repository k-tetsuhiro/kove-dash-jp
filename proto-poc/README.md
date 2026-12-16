# KoveDash JP · Python bench test

[日本語 README](../README.md) · [English README](../README.en.md) · [Protocol notes](PROTOCOL.md)

This early proof of concept checks the projection handshake and the layout of an H.264 frame on one computer. It requires Python 3. You can run it without a bike or Android Studio.

**The TCP roles differ on the bike.** In this local test the sender connects to a stub. On supported SiQi hardware, the phone listens and the dash initiates the video connection after the rider holds UP. For the real connection sequence, see [How it works](../README.en.md#how-it-works).

## Run locally

Open two terminals in `proto-poc/`. Start the listener in the first terminal.

```sh
python3 stub_dash.py --bind 127.0.0.1 --once
```

In the second terminal, send the bundled 1280 × 640 test pattern.

```sh
python3 send_frame.py --dash 127.0.0.1 \
  --frame assets/test_frame.h264
```

Both scripts default to TCP 15456. Look for `handshake OK`, platform `android`, width `1280`, height `640` and a list of H.264 NAL units in the listener output. The listener exits when the sender disconnects.

## Frame format

The 69-byte handshake consists of a flag byte (`0x00`), a 64-byte zero-padded platform name and two big-endian 16-bit integers for width and height. Raw Annex B video follows. This local test omits the separate heartbeat connection.

## Generate a test frame

To try another pattern without replacing the bundled file, run the following with FFmpeg and pass `sample.h264` to `--frame` above.

```sh
ffmpeg -f lavfi -i "testsrc2=s=1280x640:r=1:d=1" \
  -c:v libx264 -frames:v 1 -profile:v high \
  -pix_fmt yuv420p -bsf:v h264_metadata=aud=insert \
  -f h264 sample.h264
```

For solid red, use `color=c=red:s=1280x640:d=1` as the input.

Modified by k-tetsuhiro for kove-dash-jp (2026).
