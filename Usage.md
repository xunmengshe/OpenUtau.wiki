## Precautions
* OpenUtau for Diffsinger is still in development and testing. The official version of OpenUtau doesn't support Diffsinger. If OpenUtau shows a update dialog, please **don't update**. You will be able to download the updated OpenUtau for Diffsinger in this forked repo.
* The package format for Diffsinger voicebanks and vocoders may change in the future and break the compatibility. Please **don't redistribute** the software, vocoder and voicebank.
* All the text files are encoded in utf-8. If you don't know what it is, please use English letters and digits only.
* You can only use English letters and digits for file names and folder names.
* If you have run into a bug, feel free to [provide feedback](https://github.com/xunmengshe/OpenUtau/issues/new?assignees=&labels=&template=bug-report.yml). It's suggested to provide a full snapshot of your OpenUtau window, your ustx file and OpenUtau log file.

### Developer notices
* Please DON'T create pull requests towards this repo. This repo is for building and releasing only. If you want to add new features to OpenUtau for Diffsinger, please fork [oxygen-dioxide/OpenUtau](https://github.com/oxygen-dioxide/OpenUtau). Diffsinger renderer is being developed in [diffsinger](https://github.com/oxygen-dioxide/OpenUtau/tree/diffsinger) branch. ENUNU X phonemizer is being developed in [nnsvs-onnx](https://github.com/oxygen-dioxide/OpenUtau/tree/nnsvs-onnx) branch.

## Usage
1. Download [OpenUtau for Diffsinger](https://github.com/xunmengshe/OpenUtau/releases). Choose the file with "DiffsingerPack" in its name (which is bundled with vocoder). Extract and run OpenUtau.exe. 
2. Download a voicebank. Drag it into OpenUtau to install.
3. Choose the singer you installed.
4. Input lyrics in hanzi or pinyin. Use `+` for slur notes. Use `AP` for breath.


### Expressions
Here are the expressions supported by DiffSinger:
  - PITD (pitch curve)
  - DYN (volume curve)
  - GENC (gender curve, need voicebank's support. See [here](https://github.com/openvpi/DiffSinger/releases/tag/v1.6.0#Overview) for details. The default range -100\~+100 equals to shifting the formant by +12\~-12 semitones.)
  - VELC (velocity curve, need voicebank's support. See [here](https://github.com/openvpi/DiffSinger/releases/tag/v1.6.0#Overview) for details. This expression will affect the speed of the head and tail of the vowels. Every increase of 100 in this expression will multiply the speed by 2.)

VELC is a custom expression defined by DiffSinger and isn't included in new projects. To add this expression into your project, click “Expreeions → Add all expressions suggested by renderers”

You can also adjust the range of each expressions in this menu.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/54425948/221748809-ae6553d7-4a6b-4ec6-8c62-ea6fefb21f10.png">
 
### Notes
- Pre-render is on by default. If your OpenUtau lags, you can turn pre-render off in preferences.
- Preferences related to Diffsinger:
  - Diffsinger Rendering speedup is 50 times by default. A smaller speedup may improve the quality of audio, but slow down the rendering.
  - If you have a discrete graphics card, you can use DirectML to make rendering faster. Please set "Machine Learning Runner" to "directml", choose your discrete graphics card in "GPU" menu, and **restart your OpenUtau**.
<img src="https://user-images.githubusercontent.com/54425948/212444421-ad399723-d2ba-4e0e-9341-3aa40f502304.png" width="400"/>

### Phonemizers
OpenUtau for Diffsinger has 4 phonemizers for Diffsinger: 
- DIFFS ZH is located in ZH category. It is based on the built-in Vogen timing model. 
- DIFFS RHY located in ZH category. It is based on the [Diffsinger rhythmizer timing model](https://github.com/openvpi/DiffSinger/releases/tag/v1.4.1) which produces better result. Before using, please [download the model](https://github.com/xunmengshe/OpenUtau/releases/download/0.0.0.0/rhythmizer_zh_opencpop_strict.dsvocoder) and drag it into OpenUtau to install.
- ENUNU X is located in General category. It is based on the NNSVS timing model. It supports any language supported by ENUNU/NNSVS. [Usage](https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage)
- ENUNU X EN is located in EN category. It is based on the NNSVS timing model. It supports English voicebanks using CMUDict and is compatible with the EN VCCV phonemizer. [Usage](https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage)

## Brief voicebank packaging guide
**Note: After packaging your voicebank, please try it on your PC to ensure it correctly installs and runs before sharing it to other users.**

1. Download an existing voicebank of your language and decompress
2. Replace the .onnx model file with your voicebank onnx file. For how to convert your voicebank to onnx format, see [Diffsinger documentation](https://github.com/openvpi/DiffSinger/blob/refactor/docs/README-SVS-onnx.md)
  - For multi-speaker models, you can export each speaker as an onnx file.
3. For non-Chinese voicebanks, replace the enunux folder with your enunux timing model. For how to convert your enunu timing model to enunux format, see [enunux documentation](https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage)
4. Open character.txt with Notepad. Edit the first line `name=xxx` to the name of your voicebank. (Encoding of text files should always be UTF-8. If you don't know what it is, please use English letters and digits only.)
5. Select all the files in the folder and compress them into a zip archive.

## Detailed voicebank packaging format specification
### voicebank packaging
Voicebanks are located at the Singers folder under OpenUtau's directory.
```
OpenUtau.exe
Singers
└─mysinger            
  ├─character.txt     #Basic information of your voicebank
  ├─character.yaml    #Voicebank information for OpenUTAU
  ├─dsconfig.yaml     #Voicebank information for Diffsinger renderer
  ├─phonemes.txt      #phonemes list, auto generated when exporting your model to onnx
  ├─acoustic.onnx     #acoustic model in onnx format
  ├─dsdict.txt        #dictionary used to train your voicebank
  └─enunux            #A folder containing all the files needed by ENUNU X phonemizer. See https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage for detail
```
#### character.txt
Only the first line "name" is necessary. All the other lines are optional.
```ini
name= Name of your voicebank
image= Voicebank logo (if used, please pack the logo .png or .bmp file into your voicebank)
author= Voicebank author
voice= Voice provider
web= Official website of your voicebank
```
Example：
```ini
name=Zhibin Diffsinger
image=zhibin.png
author=Chisong
voice=Chisong
web=http://zhibin.club/
```
#### character.yaml
Don't manually edit this file
```yaml
text_file_encoding: utf-8
portrait_opacity: 0.67
default_phonemizer: OpenUtau.Plugin.Builtin.EnunuOnnxPhonemizer
```
#### dsconfig.yaml

**（Note: dsconfig.yaml isn't the config file used in voicebank training. Please follow the format below）**：
```yaml
phonemes: phonemes.txt    
acoustic: acoustic.onnx   
vocoder: nsf_hifigan      #Vocoder package name used by your voicebank

# Expressions related configs. You can copy thie part from your training config

# random_pitch_shifting and use_key_shift_embed are related to gender expression. See https://github.com/openvpi/DiffSinger/releases/tag/v1.6.0
# This part is needed only when your voicebank is exported with --expose_gender . 

# random_time_stretching and use_speed_embed are related to velocity expression. See https://github.com/openvpi/DiffSinger/releases/tag/v1.7.0
# This part is needed only when your voicebank is exported with --expose_velocity . 
augmentation_args:
  random_pitch_shifting:
    range: [-5., 5.]
    scale: 1.5
  random_time_stretching:
    domain: log
    range: [0.5, 2.0]
    scale: 1.5
use_key_shift_embed: true
use_speed_embed: true
```

## Advanced Features
### Export DiffSinger Script (.ds)
DiffSinger script (.ds) is the input file for DiffSinger command line inference. If you are a voicebank developer, you can preview your voicebank during training with DiffSinger Script.

Notice: DiffSinger script only contains phoneme and parameters. It can't be edited or converted to singing synthesis project formats. Ds files may be incompatible across diffsinger versions or training config. If you want to share your work, please share .ustx file instead.

How to export diffsinger script
- Choose the appropriate phonemizer and ensure the project plays correctly in OpenUtau for DiffSinger. If you need to export the "gender" expression, please select a voicebank that supports gender and is trained with the same config with your voicebank.
- Click "File → Export Project → Export DiffSinger Script"

## FAQ
### How is the future of thie project? Will it be merged into the official OpenUtau releases?

There are plans to merge DiffSinger into the official OpenUtau releases. However, both Diffsinger and this repo are experimental and in active development, and APIs may change in the future. So it is being developed separately.

Updates of OpenUtau will be synced to the diffsinger fork, so that diffsinger users can enjoy the latest features from the OpenUtau community.