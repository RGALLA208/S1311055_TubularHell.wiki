


# === INTRODUCTION ===
**Welcome to the S1311055 (Tubular Hell) wiki!**
Tubular Hell is an attempt at recreating the famous characteristics of the Ibanez Tube Screamer Overdrive pedals. 

# === WHAT DOES IT DO? ===
The Tubular Hell pedal is a straightforward Overdrive plugin that is best suited to use with electric guitars. Through a wide selection of Soft and Hard clipping algorithms, the pedal is capable of adding bite or warmth to its input. The
added ability to filter the output provides additional control on the tone and intensity of the result.

## The GUI
![](https://imgur.com/a/Gl0UUeq)
The Plugin is broken down into two halves, the Overdrive controls and the Filter section.
![GUI Sections](https://imgur.com/CXEdkBa)###  The Overdrive controls
These are on the top half of the plugin and these consist of; Input Gain, Wet Mix, Output Gain and Distortion Type.

### Filter Controls
The bottom half of the plugin holds the Filter Section, which holds the Cutoff, Resonance, Saturation and Filter Type controls.

# === ALGORITHMS ===
The following algorithms were used to distort and clip the input signal, each has different characteristics from the other. The Soft-Clip and the aTan option, in particular, is the best simulation of an overdrive.
## [1] - aTan:
The aTan function (as seen below), is one of the best-suited waveshaping algorithms for Overdrive. By its inherent nature, its value never reaches '1' meaning that it soft-clips the signal. This makes it one of the key functions used in simulating any kind of 'Tube Sound' warmth.
[https://imgur.com/L6gKR5E](tanh Function)

## [2] - Hard-Clip:
The Hard-Clip function (as seen in the code below) distorts the signal the heaviest, it provides a hard threshold at either side of axis. If this threshold is crossed the value is set to the threshold, therefore the lower the threshold the harder the clipping. In this plugin's case, the hard clipping affects the wave asymmetrically, by applying a harder threshold to the negative side, resulting in a higher level of distortion on this side.
If the input gain is set significantly high and the threshold low, the output would closely resemble a square wave.

Code:
`float Plusthreshold = 1.0f; // Thresh1 = 1.0
			float Negthreshold = -0.8f; // Thresh Neg = -0.8
			
			if (in > Plusthreshold)
				out = ((Plusthreshold * wet) + (cleanSignal * (1.f - wet)));
			else if (in < -Negthreshold)
				out = ((-Negthreshold * wet) + (cleanSignal * (1.f - wet)));
			else
				out = ((in * wet) + (cleanSignal * (1.f - wet)));
		}`
## [3] - Soft-Clip:

## [4] - Soft-Clip Exponential:

## [5] - Full-Wave Rectifier:

## [6] - Half-Wave Rectifier:


# === GOALS ACHIEVED ===


# === FUTURE DEVELOPMENTS ===

## Implementing Oversampling:
Developing the ability to Oversample input signals using the 'Oversample' classes of the DSP modules would greatly reduce the presence of aliasing nonharmonic frequencies. 

## Filter Stages:
To effectively simulate the Ibanez Tube Screamer, the development of two cascading High-pass filters (at fixed cutoffs) followed by a Low-pass at the output is necessary. This could not be implemented to full operation, unfortunately, but could one of the most important areas for further expansion.

## Multi-Band Processing:



# === KNOWN BUGS/ISSUES ===

## Unreliable Tanh algorithm

## Clicks when changing parameters

