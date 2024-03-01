The decoder is designed to run in 2 stages.

## Initialise
Will read the header based upon the file type and source (File, stdin, Stream), and populate data in this structure
```
Associated Structure: AudioDecoder
Parameters: None
Returns: Error
```

```
type AudioDecoder struct {
	SampleRate  int`
	BitDepth    int
	NumChannels int
	Size        uint32 // Size of the audio data
	Type        string
	Filename    string // Added for file reading
	WavDecoder  *foxWavReader.WavReader
	FrameSample int
	DebugFunc   func(string) // enables the use of an external debug function supplied at the application level - expect to use foxLog

}
```


* SampleRate - SampleRate of the incoming stream
* BitDepth - Bit Depth of the incoming stream
* NumChannels - Number of Audio Channels in the incoming stream, not to be conflated with Go Channels
* Size - Data size. This should be the size of the audio signal and should exclude header and meta data
* Type - At the moment only WAV is supported, it should be a simple matter to extend this to PCM. Other types may be added if required.
* Filename - It is possible to read a file directly rather than from Stdin or an existing bytestream. If this is the case the source Filename should be 
* supplied
* WavDecoder - assign the decoder to be used. At the moment I am not sure whether to have a different field for each decoder type or one generic one.
* FrameSample - Size of a single sample across multiple channels taking into account the BitDepth
* DebugFunc - Function used for Debugging. It is therefore possible to use different debug loggers and the default one, which only prints to screen.

**NB: the code is alpha, so the structure is subject to change**

## Example usage:

```
package examplePackage

import (
"fmt"
foxAudioDecoder "github.com/Foxenfurter/foxAudioLib/foxAudioDecoder"
)

//Incomplete function,  used for illustration
func example() {
myDecoder := &foxAudioDecoder.AudioDecoder{
		Filename: "C:\\Users\\jonat\\Music\\Resolution\\Pencil_24192.wav",
		Type: "Wav",
	}
	fmt.Println("Test: Decoding input file... ", myDecoder .Filename)
//*** Initialise HERE! ***
	err := myDecoder.Initialise()
	if err != nil {
		println("Test: Error initializing AudioDecoder: %v", err)
	}
//... Rest of function
}
```

