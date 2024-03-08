# Configuration
The configuration process will be run if needed at the startup of the Audio Processor. It is likely that the configuration process will be optimised, so that it is only fully run if one of the key parameters changes.

**Arguments** - the arguments may change the source file type (e.g. from WAV to PCM) and may have an indication of the sampleRate and Number of channels.
If the sampleRate and/or the Number of channels changes then most of the config will need to rebuilt. If the file type changes than the decoder will need to be changed.
The output format will also form part of the Arguments and will influence the initialisation of the Encoder.

**Signal Header** - once the signal Header is read then the sampleRate  and Number of channels will be known. If the sampleRate and/or the Number of channels changes then most of the config will need to rebuilt. If the file type changes than the decoder will need to be changed. From an efficiency point of view the change in SampleRate and/or Number of Channels should be tested once both the Arguments and the Signal Header has been read.

**Settings** - The App Settings can be used to pass locations of the log folder etc to the application. It is also a convenient mechanism to pass system level changes from the Setup scripts to the application. These changes will not normally change the Config Build however.

**DSP Config** - The details of the Config to be used including any filters and filter files to be used are contained in the DSP Config file. If the Config is changed it is most likely that a full build of the Config will be needed. There are a couple of optimisations that could be considered.
1. Test Each setting in the application vs the equivalent DSP Config and rebuild the selected element.
2. Add a time-stamp to the DSP Config file and read this into the application, each time the file is amended the time-stamp can be updated. The application can therefore compare time-stamps and if the data is stale, rebuild the filters.

Option 1. is possibly more efficient at the expense of greater complexity.

## Overview of the Config builder process

```mermaid
sequenceDiagram
Arguments-> Setup : Read Arguments
Setup -> Decoder : Identify Decoder
Decoder -> Setup : Read signal Header
Setup -> ConfigBuilder : Set SampleRate, NumChannels
Settings -> Setup : Read App Settings
Setup -> ConfigBuilder : Set Config Location
Config -> ConfigBuilder : Read DSP Config
ConfigBuilder -> ConfigBuilder : Create Config for each Channel
ConfigBuilder -> ConfigBuilder : Create PEQ Impulse for each Config
ConfigBuilder -> Decoder : Load FIR Filter 
ConfigBuilder -> Resampler : Resample & Normalise FIR Filter
ConfigBuilder -> ConfigBuilder : Merge PEQ & FIR Filters 
```