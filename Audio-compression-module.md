In order to run the compression module locally, the environment variable `COMPRESSION_MODULE_ACTIVE` at `config.py` needs to be set to `True`. 

### Edit the following field in the `config.py` file:
```bash
COMPRESSION_MODULE_ACTIVE = True # by default is set to False
```

It's required to execute the following commands, the first for the installation of the `pydub` package (see **NOTE 1**) and the other to run the thread. 

```bash
pip install pydub

python compress_thread.py
```

## NOTES:

1- [Install FFMPEG](https://gist.github.com/barbietunnie/47a3de3de3274956617ce092a3bc03a1). `pydub` needs either `sudo apt install ffmpeg` (Linux) or `brew install ffmpeg` (Mac) in order to function correctly.