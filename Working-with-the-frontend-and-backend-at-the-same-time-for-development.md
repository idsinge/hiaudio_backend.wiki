### Clone the repository including git submodules
```bash
git clone --recurse-submodules --remote-submodules https://github.com/idsinge/hiaudio_backend.git

cd hiaudio_backend
```

### If you already have the backend repo then inside run the following command:
```bash
git submodule update --init --recursive
```

### Edit the following variable in the `config.py` file

Set to `True`
```bash
DEV_FRONTEND = True # default False
```

### Install Node.js
More info: https://nodejs.org/en/download

In a different termimal inside the backend directory run the following commands:
```bash
cd hiaudio_webapp

npm i

npm run dev
```

## Keep up to date `hiaudio_demoapp` and `waveform-playlist` submodules:

```bash
git submodule update --recursive --remote --merge
```
