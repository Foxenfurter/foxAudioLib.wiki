There are 2 options when applying delay:
1. Delay to run at the start of the process before any convolution is done
2. Delay to run at the end of the after convolution

Either way to avoid gaps when playing sequential tracks which have been recorded without gaps (i.e gapless processing) it will be necessary to handle residual audio. This will be both any remnant left after convolution, which has yet to be processed and any audio in the delayed channel(s) buffer.

This data will need to be written out to files and loaded as part of the next invocation. 
There are 2 scenarios where we may want to dispose of this data.
1 Where the sample rate has changed between tracks - so we need to test that the restored "tails" have the same sample-rate as the incoming stream
2 Where the tails were created in the past. I think 1 hour is a reasonable compromise.

The order in which the tails are loaded should reflect the order that they were created. So we delay first then we load the delay tail(s) first and vice versa.

When to use delay.
Delay is used to correct for issues with speaker placement it is not a sound effect. So we only need to use delay if there is a placement issue and the correction filters do not have time correction.


REW and other correction software apparently correct for timing errors in the wav FIR filters that they create. So we need users to be aware of this. It may be possible to check the impulses for delayed channels as they are imported - we would need to search for peak level and record the offset. If the channels have an offset of the peak then delays are likely built in. We can therefore throw a warning if the impulse has an offset between channels and there is a delay filter.
## Sampled Code

`maxGain, peakSample := calculateMaxGain(audioData)`
`if peakSample != -1 {`
    `fmt.Printf("Peak of %.2f at sample %d (%.2fms @48kHz)\n", `
        `maxGain, peakSample, float64(peakSample)/48.0)`
`} else {`
    `fmt.Println("No valid audio data")`
`}`
`To handle multiple channels:`

`go`
`Copy`
`func processImpulse(impulse [][]float64) {`
    `for ch, data := range impulse {`
        `max, pos := calculateMaxGain(data)`
        `fmt.Printf("Channel %d: Peak %.2f at sample %d\n", ch, max, pos)`
    `}`
`}`

 