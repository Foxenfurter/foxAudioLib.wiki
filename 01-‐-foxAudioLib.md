# foxAudioLib
foxAudiolib is a GO (golang) library for the implementation of Audio DSP for Music playback. The vision is that the library is simple to use, and reasonably fast. It is not intended to be fully comprehensive and cover every conceivable use-case.

Initially it is being built to support a LMS (aka (Squeezebox Server) plugin for DSP that will slot into the audio transcoding chain.

Features

* Read a WAV or raw PCM file from stdin
* Output a WAV file via stdout
* read a pre-saved JSON config file which contains DSP settings
* Build Parametric EQ filters based off the input sampling rate and settings in the DSP Config File, filters will be converted to a FIR Impulse filter, and will include:
> * Peak/Notch
> * High/Low Pass
> * High/Low Shelf
> * Loudness - based off listening level
* Load any referenced FIR Impulse file from a settings folder and if necessary merge with the PEQ Filter
* Apply additional filers for overall gain, channel specific gain (balance), delay, and "wideness"
* Gapless playback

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
@enduml
```