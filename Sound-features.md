Extraction of features is a very important part in analyzing and finding relations between different things. Feature extraction is required for classification, prediction and recommendation algorithms.

The audio signal is a three-dimensional signal in which three axes represent time, amplitude and frequency.

![Signal processing ](https://cdn-images-1.medium.com/max/1600/1*kLLpD8FvzOcMmuxf4cT0Pw.png)

`mfcc, chroma, mel, spect, tonnetz = fex.extract_feature(ns,fs)`

### Fourier spectrum

- Obtained by applying a Fourier transform on the time signal

![Frequency domain](https://cdn-images-1.medium.com/max/1600/1*rT54GmJmFG0PU9OQHzQUVg.png)

### MFCC (Mel Frequency Cepstral Co-efficients)

- Take the log of the magnitude of the Fourier spectrum

- Then again take the spectrum of this log by a cosine transformation

- Result: spectrum of the log of the spectrum of the time signal -> was named cepstrum 

MFCC: The coefficients that make up the Mel-frequency cepstrum: 

![Cepstral coefficients](https://cdn-images-1.medium.com/max/1600/1*dWnjn5LLS0j8St53ACwqSg.jpeg)

### Mel scale 

Def: a scale that relates the perceived frequency of a tone to the actual measured frequency. 

It scales the frequency in order to match more closely what the human ear can hear (humans are better at identifying small changes in speech at lower frequencies, The range of human hearing is 20Hz to 20kHz). 

A frequency measured in Hertz (f) can be converted to the Mel scale using the following formula :

![Mel scale](https://cdn-images-1.medium.com/max/1600/1*64Wucrt-BeUH9ZVyOHyi2A.jpeg)

Here, Filter Bank refers to the mel filters (coverting to mel scale) and Cepstral Coefficients are nothing but MFCCs.



### References:

[Extract features](https://towardsdatascience.com/extract-features-of-music-75a3f9bc265d) 

[Dummy to MFCC](https://medium.com/prathena/the-dummys-guide-to-mfcc-aceab2450fd)