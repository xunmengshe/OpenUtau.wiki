## Precautions
1. Currently Diffsinger only supports Mandarin Chinese voicebanks. More languages are in development.
2. OpenUtau for Diffsinger is still in development and testing. The official version of OpenUtau doesn't support Diffsinger. If OpenUtau shows a update dialog, please **don't update**. You will be able to download the updated OpenUtau for Diffsinger in this forked repo.
3. The package format for Diffsinger voicebanks and vocoders may change in the future and break the compatibility. Please **don't redistribute** the software, vocoder and voicebank.
4. All the text files are encoded in utf-8. If you don't know what it is, please use English letters and digits only.
5. You can only use English letters and digits as file names and folder names.

## Usage
1. Download [OpenUtau for Diffsinger](https://github.com/xunmengshe/OpenUtau/releases), extract, and run OpenUtau.exe
2. Download the [vocoder](https://github.com/xunmengshe/OpenUtau/releases/download/0.0.0.0/nsf_hifigan.dsvocoder). Drag it into OpenUtau to install.
3. Download a voicebank. Drag it into OpenUtau to install.
4. Choose the singer you installed.
5. Input lyrics in hanzi or pinyin. Use `+` for slur notes. Use `AP` for breath.

### Notes
- Supported expressions: PITD (pitch curve), DYN (volume curve)
- Pre-render is on by default. If your OpenUtau lags, you can turn pre-render off in preferences.
- Preferences related to Diffsinger:
  - Diffsinger Rendering speedup is 50 times by default. A smaller speedup may improve the quality of audio, but slow down the rendering.
  - If you have a discrete graphics card, you can use DirectML to make rendering faster. Please set "Machine Learning Runner" to "directml", choose your discrete graphics card in "GPU" menu, and **restart your OpenUtau**.
<img src="https://user-images.githubusercontent.com/54425948/212444421-ad399723-d2ba-4e0e-9341-3aa40f502304.png" width="400"/>

### Phonemizers
OpenUtau for Diffsinger has two phonemizers for Diffsinger: "DIFFS ZH" and "DIFFS RHY". Both are located in ZH category.
- DIFFS ZH is based on the built-in Vogen timing model. 
- DIFFS RHY is based on the [Diffsinger rhythmizer timing model](https://github.com/openvpi/DiffSinger/releases/tag/v1.4.1) which produces better result. Before using, please [download the model](https://github.com/xunmengshe/OpenUtau/releases/download/0.0.0.0/rhythmizer_zh_opencpop_strict.dsvocoder) and drag it into OpenUtau to install.