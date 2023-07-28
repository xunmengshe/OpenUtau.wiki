## Precautions
* OpenUtau for Diffsinger is still in development and testing. The official version of OpenUtau doesn't support Diffsinger. If OpenUtau shows a update dialog, please **don't update**. You will be able to download the updated OpenUtau for Diffsinger in this forked repo.
* If you run into a bug, feel free to [provide feedback](https://github.com/xunmengshe/OpenUtau/issues/new?assignees=&labels=&template=bug-report.yml). It's suggested to provide a full snapshot of your OpenUtau window, your ustx file and OpenUtau log file.

### Developer notices
* Please DON'T create pull requests towards this repo. This repo is for building and releasing only. If you want to add new features to OpenUtau for Diffsinger, please fork [oxygen-dioxide/OpenUtau](https://github.com/oxygen-dioxide/OpenUtau). Diffsinger renderer is being developed in [diffsinger](https://github.com/oxygen-dioxide/OpenUtau/tree/diffsinger) branch. ENUNU X phonemizer is being developed in [nnsvs-onnx](https://github.com/oxygen-dioxide/OpenUtau/tree/nnsvs-onnx) branch.

## Usage
1. Download [OpenUtau for Diffsinger](https://github.com/xunmengshe/OpenUtau/releases). 
- Windows: Download OpenUtau-win-\<version\>-DiffsingerPack.zip (which is bundled with vocoder). Extract and run OpenUtau.exe. 
- MacOS: Download OpenUtau-osx-\<version\>.zip , launch OpenUtau, and drag [vocoder](https://github.com/xunmengshe/OpenUtau/releases/download/0.0.0.0/nsf_hifigan.dsvocoder) into OpenUtau window to install.
2. Download a voicebank. Drag it into OpenUtau to install.
3. Choose the singer you installed.
4. Input lyrics. Use `+` for slur notes. Use `AP` for breath.

See [OpenUtau documentation](https://github.com/stakira/OpenUtau/wiki/Getting-Started#tracks) for detailed guide.

### Expressions
Here are the expressions supported by DiffSinger:
  - PITD (pitch curve)
  - DYN (volume curve)
  - GENC (gender curve, need voicebank's support. See [here](https://github.com/openvpi/DiffSinger/releases/tag/v1.6.0#Overview) for details. The default range -100\~+100 equals to shifting the formant by +12\~-12 semitones.)
  - VELC (velocity curve, need voicebank's support. See [here](https://github.com/openvpi/DiffSinger/releases/tag/v1.6.0#Overview) for details. This expression will affect the speed of the head and tail of the vowels. Every increase of 100 in this expression will multiply the speed by 2.)

VELC is a custom expression defined by DiffSinger and isn't included in new projects. To add this expression into your project, click “Expreeions → Add all expressions suggested by renderers”

You can also adjust the range of each expression in this menu.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/54425948/221748809-ae6553d7-4a6b-4ec6-8c62-ea6fefb21f10.png">
 
### Notes
- Pre-render is on by default. If your OpenUtau lags, you can turn pre-render off in preferences.
- Preferences related to Diffsinger:
  - Diffsinger Rendering speedup is 50 times by default. A smaller speedup may improve the quality of audio, but slow down the rendering.
  - If you use Windows and have a discrete graphics card, you can use DirectML to make rendering faster. Please set "Machine Learning Runner" to "directml", choose your discrete graphics card in "GPU" menu, and **restart your OpenUtau**.
<img src="https://user-images.githubusercontent.com/54425948/212444421-ad399723-d2ba-4e0e-9341-3aa40f502304.png" width="400"/>

### Phonemizers
OpenUtau for Diffsinger has 5 phonemizers for Diffsinger

In most cases you don't need to manually choose phonemizer. OpenUtau will choose the phonemizer suitable for your voicebank automatically.
- DIFFS is located in General category. It is based on the latest Diffsinger Variance model. It supports custom languages.
- DIFFS ZH is located in ZH category. It is based on the built-in Vogen timing model. 
- DIFFS RHY located in ZH category. It is based on the [Diffsinger rhythmizer timing model](https://github.com/openvpi/DiffSinger/releases/tag/v1.4.1) which produces better result. Before using, please [download the model](https://github.com/xunmengshe/OpenUtau/releases/download/0.0.0.0/rhythmizer_zh_opencpop_strict.dsvocoder) and drag it into OpenUtau to install.
- ENUNU X is located in General category. It is based on the NNSVS timing model. It supports any language supported by ENUNU/NNSVS. [Usage](https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage)
- ENUNU X EN is located in EN category. It is based on the NNSVS timing model. It supports English voicebanks using CMUDict and is compatible with the EN VCCV phonemizer. [Usage](https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage)

## Current Limitations
- Energy and Breathiness curves are not supported
- Multi-speaker timing and pitch models are not supported

## FAQ
### What is the relationship between DiffSinger and Diff-SVC? Can I use Diff-SVC models on DiffSinger?
Though they have similar names, DiffSinger has nothing to do with Diff-SVC. DiffSinger is a singing voice synthesis (SVC) software that takes sheet music input and produce singing voice. Diff-SVC is a vocal changer. Both their names start with "diff" because they are based on diffusion model. 

DiffSinger doesn't support Diff-SVC models. You can train a DiffSinger model separately with the original audio data.

### How is the future of thie project? Will it be merged into the official OpenUtau releases?

There are plans to merge DiffSinger into the official OpenUtau releases. However, both Diffsinger and this repo are experimental and in active development, and APIs may change in the future. So it is being developed separately.

Updates of OpenUtau will be synced to the diffsinger fork, so that diffsinger users can enjoy the latest features from the OpenUtau community.