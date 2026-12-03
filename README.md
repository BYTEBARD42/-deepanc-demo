# DP-CRN: listening demo

Listen to active noise control with **DP-CRN**, a compact dual-path BiLSTM convolutional recurrent network for deep active noise control:
https://bytebard42.github.io/-deepanc-demo/

The page plays the simulated error-microphone signal without ANC, with FxLMS, and with DP-CRN: for engine, factory, babble and speech-shaped noise, a noise that changes mid-signal, and speech in engine, factory and babble noise (5 dB SNR). Every clip in an example shares one gain, so loudness differences are the real cancellation.

- `index.html`: the listening page
- `audio/`: 16 kHz WAV clips; `img/`: their spectrograms
- `papers/`: full and short paper (PDF)

Ayush Kumar (2301EC08), Arpit Raj (2301EC07). Supervised by Dr. Somanath Pradhan.

Speech excerpts are from the TIMIT corpus (LDC93S1); noise from NOISEX-92.
