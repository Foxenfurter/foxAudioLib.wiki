# Overlap-Save Convolution Method

This method efficiently computes the convolution of a long signal (input data) with a shorter filter (impulse response). Here's a breakdown of the process, addressing the element handling:

## Lengths

L (Length of Output): This is the desired length of the final result after convolution.
M (Filter Length): This is the number of elements in the filter (impulse response).
N (Block Size): This is a combined length specifically chosen for this method. It's calculated as L + M - 1.
Steps:

## Data Blocking

The input data is chopped into smaller, overlapping blocks of size N.
Each block overlaps with the previous block by M-1 elements. To achieve this overlap, the last M-1 elements of the previous block are appended to the beginning of the current block.
The first block might have its initial M-1 elements set to zero (depending on the implementation).
Frequency Domain Conversion:

A Discrete Fourier Transform (DFT) is computed for each data block of size N. This transforms the data from the time domain to the frequency domain.
The filter's impulse response is also transformed to the frequency domain using DFT (typically pre-computed and stored).
Multiplication in Frequency Domain:

The DFT of each data block is multiplied by the DFT of the filter in the frequency domain. This multiplication essentially performs the convolution in the frequency domain.
Inverse Transform and Overlap Handling:

An Inverse Discrete Fourier Transform (IDFT) is applied to the product obtained in step 3. This brings the result back from the frequency domain to the time domain.
However, due to the way data is blocked, the first M-1 elements of the IDFT result are discarded because they contain artifacts from the overlapping blocks (aliasing).
The remaining L elements of the IDFT result represent the actual convolution for that block.
Saving Overlap and Combining Results:

The last M-1 elements of each block's IDFT result (not discarded) are saved. These will be used to create better continuity in the final output.
These saved elements become the first M-1 elements of the next data block before performing the steps mentioned above (effectively creating overlap).
Final Output Construction:

After processing all data blocks, the L elements (without the discarded M-1 elements) from each block's IDFT result are stitched together to form the final output, which represents the convolution of the original data with the filter.
Benefits:

This method is computationally efficient compared to directly calculating the convolution of a long signal with a filter.
It breaks down the problem into smaller, manageable chunks.
Key Point:

We discard the first M-1 elements of the IDFT result due to aliasing, and we keep the last M-1 elements for overlap in the next block.

# Practical Considerations
I have now got this working - albeit on a test rig.

The idea is the we are trying to simulate the behaviour of the convolver running against one single signal file instead of it being broken into chunks.

The issue is that at the boundaries of the signal blocks, the convolution calculation will be incomplete - hence we need to add back in the signal that would have been present if we were not chunking up the data into blocks. This is referred to as the overlap and is saved from the end of the previous iteration and **crucially it is saved before the data has been convolved.**

To do this we can pre-compute an ideal length for the signalblock to be used within the convolution and the size of the overlap we want.
given a filter impulse of size M we calculate the ideal length L to be NextPowerof2 of ( M * 2 ) - I think 2 is abritrary but we need a multiple of the impulse
We then create a zero padded impulse of length L and run it through FFT and save this away for each convolution we want to run. (i.e. convert the impulse to complex number, fill in the first part of the padded impulse with the result and pad the remaining space with zeros)

The overlap size is pre-computed to be M-1 

Create an empty overlap this will be of using the pre-calculated overlap length and will be stored as a complex number. The overlap should not be zero padded

Next, calculate the signal Block Length (N) - this is the length of the block that we want to send into the Convolver. As we are going to be adding an overlap each time - we want the signal Block to be the ideal length L - overlap length - so N = L - M - 1

The Overlap Save will be written as a wrapper around a standard convolution process, which will ingest complex numbers as input. This gives us the ability to slot in different convolver engines without having to we-write the streaming logic

We do not know in advance how long the signal block will be so we will use a read buffer and a swap buffer to ensure that signalBlocks are the correct length for the convolver. Given that we can do this..

## Block processing
* load a signal block of length N
* create a virtual signal block by joining the overlap and the incoming signal together (overlap first)
* convert the virtual signal block to a complex number
* save the next overlap (for the next iteration) by copying data from the end of the complex signal starting from point N. 
* fft the complex signal and then convolve this with the fft of the impulse
* inverse fft the result
* convert the result from complex back to float
* output the tail end of the result ( start position m-1: end position L )
**repeat for all blocks**

NB we may be left with a leftover tail that we need for gapless etc. This will be handled separately

 






