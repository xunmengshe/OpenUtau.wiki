## Precautions
* The package format for Diffsinger voicebanks and vocoders may change in the future and break the compatibility.
* All the text files should be encoded in utf-8. If you don't know what it is, please use English letters and digits only.
* You can only use English letters and digits for file names and folder names.
* If you have run into a bug, feel free to [provide feedback](https://github.com/xunmengshe/OpenUtau/issues/new?assignees=&labels=&template=bug-report.yml). It's suggested to provide a full snapshot of your OpenUtau window, your ustx file and OpenUtau log file.

## Brief voicebank packaging guide
**Note: After packaging your voicebank, please try it on your PC to ensure it correctly installs and runs before sharing it to other users.**

1. Download an existing voicebank of your language and decompress
2. Replace the .onnx model file with your voicebank onnx file. For how to convert your voicebank to onnx format, see [Diffsinger documentation](https://github.com/openvpi/DiffSinger/blob/refactor/docs/README-SVS-onnx.md)
  - For multi-speaker models, you can export each speaker as an onnx file.
3. For non-Chinese voicebanks, replace the enunux folder with your enunux timing model. For how to convert your enunu timing model to enunux format, see [enunux documentation](https://github.com/oxygen-dioxide/nnsvs-onnx/wiki/Usage)
4. Open character.txt with Notepad. Edit the first line `name=xxx` to the name of your voicebank. (Encoding of text files should always be UTF-8. If you don't know what it is, please use English letters and digits only.)
5. If your voicebank supports GENC or VELC expressions, please edit dsconfig.yaml like [this](#dsconfigyaml)
6. Select all the files in the folder and compress them into a zip archive.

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
singer_type: diffsinger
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

## Export DiffSinger Script (.ds)
DiffSinger script (.ds) is the input file for DiffSinger command line inference. If you are a voicebank developer, you can preview your voicebank during training with DiffSinger Script.

Notice: DiffSinger script only contains phoneme and parameters. It can't be edited or converted to singing synthesis project formats. Ds files may be incompatible across diffsinger versions or training config. If you want to share your work, please share .ustx file instead.

How to export diffsinger script
- Choose the appropriate phonemizer and ensure the project plays correctly in OpenUtau for DiffSinger. If you need to export the "gender" expression, please select a voicebank that supports gender and is trained with the same config with your voicebank.
- Click "File → Export Project → Export DiffSinger Script"