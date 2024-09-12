# Main idea
Adaptive fact learning system that incorporates speech analysis to track confidence/uncertainty of facts. By using already existing speech recognition/transcription software (e.g. [RealtimeSTT](https://github.com/KoljaB/RealtimeSTT?tab=readme-ov-file)), the system evaluates whether the answer is correct or not. This is nothing new of course, therefore, our system additionally investigates the power spectrum of the soundwave using MFC (or a similar application of FFT) to recognize doubt in the answer (binomial/continuous; we are not sure yet), which can, for example, manifest in the form of higher pitch. We then want to implement this as an additional parameter in the decay of activation [d(t)=c∗e^(A(t−1))+α], or implement this in the rate of forgetting _α_. By doing so, we hope to optimize the timing of repeated presentation of an item even better. 

# Algorithm
... Linas
## Incorporating a user model
...

# User interface
...
#TODO: Will be making this image smaller and adding another image to show what happens if you respond correctly/incorrectly. Under that, I'll add some text explaining the design.
![](https://github.com/UserModelling2425/user-modelling-project-neural-navigators/blob/9bf56102ffde9556518ec39a2fa67b7f295162b0/Images/UI_Design_Protoype.png)