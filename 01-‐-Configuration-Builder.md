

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