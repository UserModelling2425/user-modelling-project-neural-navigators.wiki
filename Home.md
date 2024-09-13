# Main idea
Adaptive fact learning system that incorporates speech analysis to track confidence/uncertainty of facts. By using already existing speech recognition/transcription software (e.g. [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT?tab=readme-ov-file)), the system evaluates whether the answer is correct or not. This is nothing new of course, therefore, our system additionally investigates the power spectrum of the soundwave using MFC (or a similar application of FFT) to recognize doubt in the answer (binomial/continuous; we are not sure yet), which can, for example, manifest in the form of higher pitch. We then want to implement this as an additional parameter in the decay of activation [d(t)=c∗e^(A(t−1))+α], or implement this in the rate of forgetting _α_. By doing so, we hope to optimize the timing of repeated presentation of an item even better. 

# Algorithm
**Prosodic Analysis**

Prosodic features include elements like pitch (fundamental frequency), speech rate, intonation, loudness, and pause patterns. Changes in these features can indicate a speaker's emotional state, including confidence.

**Key Features:**

* Pitch: Confident speakers tend to have more controlled and stable pitch. Nervous or uncertain speakers may exhibit pitch variability.
* Speech Rate: Confident speakers often maintain a steady speech rate, while hesitant or uncertain individuals may have slower or more erratic speech patterns.
* Loudness: Confident speakers are generally louder and more assertive, while less confident individuals may speak more quietly.

**Algorithms:**

* Hidden Markov Models (HMMs): Used to model the temporal variations in prosodic features.
* Gaussian Mixture Models (GMMs): Often used to classify prosodic features into confidence levels.
* Support Vector Machines (SVMs): Applied to prosodic features for classification of confident vs. non-confident speech.
* Mel-frequency cepstral coefficients (MFCCs) and spectral properties can be used to train machine learning models for detecting confidence.

MFCC is used as first step in any automatic speech recognition. Short term power spectrum of any sound represented by the Mel frequency cepstral (MFC) and combination of MFCC makes the MFC. It can be derived from a type of inverse Fourier transform(cepstral) representation. MFC allows a better representation of sound because in MFC the frequency bands are equally distributed on the Mel scale which approximates the human auditory system’s response more closely.

Could use a simple Convolutional Neural Network (CNN) to learn complex patterns in acoustic features to distinguish confident vs. non-confident speech.
We could also use one of available tools based on Praat to extract prosodic features.

## Incorporating a user model
The adaptive fact learning system itself is based on SlimStampen/MemoryLab ([original paper](https://research.rug.nl/en/publications/predicting-university-students-exam-performance-using-a-model-bas)), which incorporates a user model through the form of a computational cognitive model based on the ACT-R framework ([book](https://academic.oup.com/book/4367)). Each fact that is learned when using the learning system is represented by a *chunk* that has a level of *activation*. The change in the level of activation is determined over time by the *decay* of activation, which is expressed through the formula:

$$d(t)=c∗e^{A(t−1)}+α$$

Given that a person's regular speech patterns are likely to be unique for any given person, the system needs to be able to track the baseline for the prosodic features of a person's speech. This creates a user model within the system that can be used to determine when a person's speech patterns diverge from their baseline. A possible way to do this is by estimating and continuously updating a distribution for each prosodic feature of a given person's speech patterns during learning. Then, by setting a threshold for each distribution, e.g. when a given value is $i\sigma$ apart from the mean in a normal distribution, diverging values of specific prosodic features can be detected when they cross the threshold. Depending on how far a value diverges from the mean, a confidence level can be determined for each prosodic feature.

# User interface
...
#TODO: Will be making this image smaller and adding another image to show what happens if you respond correctly/incorrectly. Under that, I'll add some text explaining the design. Create a starting/menu screen.
![](https://github.com/UserModelling2425/user-modelling-project-neural-navigators/blob/9bf56102ffde9556518ec39a2fa67b7f295162b0/Images/UI_Design_Protoype.png)