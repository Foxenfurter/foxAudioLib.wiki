```mermaid
graph LR
A[Pre-Requisites] --> B{Channels Known, FIR Resampled}
B --> C{Create PEQ per Channel}
B --> D{Create Convolver per Channel}
E[1 PEQ, 2+ Channels] --> F{PEQ to Channels 1 & 2}
E --> G{Map PEQ to each Channel, Max of Channels or PEQs}
C & D --> H{Read DSP Config, Get PEQ Filters}
H --> E
F & G --> I{Apply FIR Filter}
J[1 FIR, Mono, 2+ Channels] --> K{FIR to Channels 1 & 2}
L[1 FIR, Stereo, 1 Channel] --> M{Left FIR to Channel 1}
N[1 FIR, Stereo, 2+ Channels] --> O{Left FIR to Channels 1 & Right to 2}
J & L & N --> P{Map FIR to Channels, Max of Channels or FIRs}
K & M & O --> Q{Merge PEQ & FIR Filters}
```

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
C and E and G and I --> J{Channel Impulse}
J --> K{Audio Processor Convolver}
```

