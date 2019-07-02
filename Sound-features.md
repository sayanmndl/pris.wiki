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

References:

[Extract features](https://towardsdatascience.com/extract-features-of-music-75a3f9bc265d) 