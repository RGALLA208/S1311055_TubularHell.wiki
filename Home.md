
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
The Hard-Clip function (as seen in the code below) distorts the signal the heaviest, it provides a hard threshold at either side of the axis. If this threshold is crossed the value is set to the threshold, therefore the lower the threshold the harder the clipping. In this plugin's case, the hard clipping affects the wave asymmetrically, by applying a harder threshold to the negative side, resulting in a higher level of distortion on this side.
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
The Soft-Clip algorithm is as the name suggests more mellow than its 'Hard-Clip' cousin. It applies a more gradual form of clipping through the use of more thresholds that each gradually clip the signal as it passes them. These algorithms are the foundation of most overdrive effects as they provide distortion without too much noise or loss of original tone.
`else if (distortionSelect == 3) { //SoftClipping
			float threshold1 = 1.0f / 3.0f; //Thresh 1 = 1/3
			float threshold2 = 2.0f / 3.0f; // Thresh2 = 2/3
		
			if (in > threshold2)
				out = 1.0f;
			else if (in > threshold1)
				out = ((((3.0f - (2.0f - 3.0f * in) * (2.0f - 3.0f * in)) / 3.0f) * wet) + ((cleanSignal * (1.f - wet) / 2.f)));
			else if (in < -threshold2)
				out = -0.8f;
			else if (in < -threshold1)
				out = ((((3.0f - (2.0f + 3.0f* in) * (2.0f + 3.0f*in)) / 3.0f) * wet) + ((cleanSignal * ((1.f - wet) / 2.f))));
			else
				out = (((1.8f* in) * wet) + ((cleanSignal * (1.f - wet) / 2.f)));`
## [4] - Soft-Clip Exponential:
The Exponential Soft-Clip is fairly similiar to the regular Soft-Clip algorithm, however it is famously more stable harmonically [2].
`else if (distortionSelect == 4) //SoftClipping exponential
		{
			if (in > 0) 
				out = (((1.0f - expf(-in)) * wet) + ((cleanSignal * (1.f - wet))));
			else
				out = (((-1.0f + expf(in)) * wet) + ((cleanSignal * (1.f - wet))));
	
		}`
## [5] - Full-Wave Rectifier:
The Full-Wave rectifier algorithm changes any negative input signals into positive ones of the same value. The benefit of doing this is the addition of an octave harmonic  [3].
`else if (distortionSelect == 5) { // Full-wave rectifier (absolute value)

			out =(((fabsf(in)) * wet) + (cleanSignal * ((1.f - wet) / 2.f)));
		}`
## [6] - Half-Wave Rectifier:
The Half-Wave rectifier makes any value less than zero then equal to zero, therefore cancelling out the negative side of the waveform.
`else if (distortionSelect == 6) { // Half-wave rectifier (absolute value)

			if (in > 0)
				out = ((in * wet) + (cleanSignal * (1.f - wet)));
			else
				out = 0;
		}`

# === FUTURE DEVELOPMENTS ===

## Implementing Oversampling:
Developing the ability to Oversample input signals using the 'Oversample' classes of the DSP modules would greatly reduce the presence of aliasing nonharmonic frequencies. 

## Filter Stages:
To effectively simulate the Ibanez Tube Screamer, the development of two cascading High-pass filters (at fixed cutoffs) followed by a Low-pass at the output is necessary [3]. This could not be implemented to full operation unfortunately, but is one of the most important areas for further expansion.

## Multi-Band Processing:
The implementation of Multi-Band processing into the plugin could provide a greatly increased degree of control across the spectrum of the signal.


# === KNOWN BUGS/ISSUES ===

## Unreliable Tanh algorithm
The TanH algorithm can occasionally not be used on startup

## Clicks when changing parameters
When switching between algorithms or Filters an audible click can be heard for a moment.

## The Mix button can be occasionally unreliable, for example working the wrong way round for Soft-Clip.
# SOURCES/REFERENCES:

### [1] - DIGITAL IMPLEMENTATION OF MUSICAL DISTORTION CIRCUITS BY ANALYSIS AND SIMULATION, David Te-Mao Yeh
### [2] - Harmonic Instability of Digital Soft-Clipping algorithms, Sean Enderby and Zlatko Baracskai 
           (https://www.dafx12.york.ac.uk/papers/dafx12_submission_45.pdf)
### [3] - Audio Effects: Theory, Implementation and Application, Joshua D. Reiss & Andrew P. McPherson
