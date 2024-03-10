

```mermaid
graph LR
A[Start] --> B{Open Audio Files}
B --> C{Error?}
C -->|No| D{Process Data}
C -->|Yes| E[Error Handling]
D --> F{PEQ Filter Creation}
D --> G{Impulse Filter Loading}
F --> H{Error?}
H -->|No| I{Convolution Setup}
H -->|Yes| E
G --> J{Error?}
J -->|No| I
I --> K{Channel Splitting}
K --> L{Convolution per Channel}
L --> M{Channel Merging}
M --> N{Encode Data}
N --> O{Error?}
O -->|No| P[End]
O -->|Yes| E
```

