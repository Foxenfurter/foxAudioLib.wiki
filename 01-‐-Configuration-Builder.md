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

## Channel Level Filters 
How does config work at the Audio Channel level
The old C# processor assumed either mono or stereo audio as the only options. It should be possible to improve on this but it will add complexity.

Pre-requisite
The number of audio channels in the signal is known.
Any FIR Filters loaded will have been resampled to the input Signal Sampling Rate

Step
1. create a PEQ Filter object for each channel
1. create a convolver object for each channel
1. read the DSP Configuration and get the PEQ Filters
> 1.   if there is only 1 PEQ Filter and 2 or more Audio Channels then apply the PEQ filter to Channels 1 & 2
> 1.   otherwise map each PEQ Filter to its corresponding Audio Channel - stop the mapping when the max number of Audio Channels or PEQ Filters is reached
> 1.   NB the same logic should be used for channel specific delay or gain (balance)
```mermaid
graph TB
A(Pre-Requisites) --> B[Channels Known, 
FIR Resampled]
B --> C[Create PEQ 
per Channel]
B --> D[Create Convolver 
per Channel]
C & D --> H[Read DSP Config, 
Get PEQ Filters]
H--1 PEQ Impulse 
and 2+ Channels --> F[PEQ to Channels 1 & 2]
H --Default--> G[Map PEQ to each Channel, Max of Channels or PEQs]


F & G --> I(Apply FIR Filter)
```
or as a state diagram...

```mermaid 
stateDiagram-v2
A:Pre-Requisites
note left of A
  Channels Known and 
  input FIR Resampled
end note
[*] --> A
state fork_state <<fork>>
A --> fork_state 
B:Create-PEQ
note left of  B
  Create 1 PEQ Filter 
  Impulse per Channel
end note
fork_state --> B
C:Create-Convolver
note left of C
    Create 1 Convolver 
    per Channel
end note
fork_state --> C

state join_state <<join>>
B --> join_state
C --> join_state
D:Get-Filters
note left of D
    Read DSP Config 
    and Get PEQ Filters
end note

join_state --> D

state fork_proc <<fork>>
D --> fork_proc
E:Single-PEQ
note left of E
    PEQ to Channels 1 & 2
end note
fork_proc --> E

F:Multiple-PEQ
note left of F
    Map PEQ to each Channel, 
    Max of Channels or PEQs
end note

fork_proc --> F

state join_proc <<join>>

E --> join_proc
F --> join_proc
note left of join_proc
 Ready to apply 
 FIR Filter
end note
join_proc  --> [*]
```


1. Apply the FIR filter
> 1. if there is only one FIR filter and it is a mono file and 2 or more Audio Channels then apply the FIR filter to Channels 1 & 2
> 1. if there is only one FIR filter and it is a stereo file and only 1 Audio Channels then apply the Left FIR filter to Channel 1
> 1. if there is only one FIR filter and it is a stereo file and 2 or more Audio Channels then apply the Left FIR filter to Channels 1 & Right to Channel2
> 1. otherwise map each FIR Filter to its corresponding Audio Channel - stop the mapping when the max number of Audio Channels or FIR Filters is reached


```mermaid
graph TB
A(From - 
Apply PEQ Filter)
A--
Mono FIR & 
2+ Signal Channels --> K[Apply FIR 
to 
Channels 1 & 2]
A--Stereo FIR & 
1 Signal Channel --> M[Apply Left FIR 
to Channel 1]
A--Stereo FIR & 
2+ Signal Channels --> O[Apply Left FIR 
to Channels 1 
& Right to 2]
A--2 + FIR & 
2+ Signal Channels --> Q[Map each FIR 
to signal Channel]

K & M & O & Q --> R[Merge PEQ & FIR Filters]


```




1. Merge PEQ and FIR Filters
> 1. For each Audio Channel test whether a PEQ Filter and FIR Filter have been applied
> 1. if there is no filter of either type for the Channel then the Audio Processor convolver impulse should be empty
> 1. if there is a PEQ filter but no FIR Filter then the PEQ Filter will be saved as the Channel Impulse for use in the Audio Processor convolver 
> 1. if there is a FIR filter but no PEQ Filter then the FIR Filter will be saved as the Channel Impulse for use in the Audio Processor convolver 
> 1. if there are both filters present, then the FIR Filter will be convolved with the PEQ Filter and the merged filter will be saved as the Channel Impulse for use in the Audio Processor convolver 

``` mermaid
graph LR
A[Channel Test] --> B{No Filter}
B --> C{Empty Impulse}
A --> D{PEQ Filter Only}
D --> E{PEQ Impulse}
A --> F{FIR Filter Only}
F --> G{FIR Impulse}
A --> H{PEQ & FIR Filter}
H --> I{Convolve Filters, Merged Impulse}
C & E & G & I --> J{Channel Impulse}
J --> K{Audio Processor Convolver}
```







 




