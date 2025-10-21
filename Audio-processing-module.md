## AUDIO PROCESSING MODULE

To use the [Acoustic ID API ](https://acoustid.org/) for audio identification, the environment variable `ACOUSTIC_ID_API_KEY` needs to be set at `.env`. Register at the website to get a valid token.

### Add to the .env file the following field:
```bash
ACOUSTIC_ID_API_KEY=*****
```

It's required to execute the following commands, for the installation of `pydub` (see **NOTE 1**) and `essentia-tensorflow` in order to run the audio processing service.

### Download the following models files and place them in the suggested locations.

1) Download and place the following models under `models/` directory:

- [genre_rosamerica-vggish-audioset-1.pb](https://essentia.upf.edu/models/classifiers/genre_rosamerica/genre_rosamerica-vggish-audioset-1.pb)


2) Download, rename the following model to `audio_mdl.pth` and place it under `process_audio_thread/pretrained_models/` directory:

- [audio_mdl.pth](https://www.dropbox.com/s/cv4knew8mvbrnvq/audioset_0.4593.pth?dl=1)


### Installation and launch

```bash
pip install -r requirements_process_audio.txt

python process_audio_thread/process_audio_thread.py
```

## NOTES:

1- [Install FFMPEG](https://gist.github.com/barbietunnie/47a3de3de3274956617ce092a3bc03a1). `pydub` needs either `sudo apt install ffmpeg` (Linux) or `brew install ffmpeg` (Mac) in order to function correctly.
