# Auto-Correlation-and-PSD
# EXPT.NO.6	SIMULATION OF AUTOCORRELATION AND PSD USING SCILAB 
# AIM:
 Write a program for Autocorrelation and PSD of signals in SCILAB and verify Wiener-Khinchin relation.

# EQUIPMENTS Needed

●	Computer with i3 Processor

●	SCI LAB

# THEORY:
The Wiener-Khinchin theorem states that the power spectral density of a wide sense stationary random process is the Fourier transform of the corresponding autocorrelation function.


<img width="372" height="59" alt="image" src="https://github.com/user-attachments/assets/459684e8-d4f5-45ab-88a7-7e9535e0d35c" />


# Algorithm
1.	Load or Define the Signal: Input your time-domain signal.
2.	Compute Autocorrelation: Calculate the autocorrelation function of the signal.
3.	Compute Power Spectral Density (PSD): Estimate the PSD of the signal, either directly using a method like Welch’s periodogram or by using the Fourier transform of the autocorrelation.
4.	Plot Results: Visualize the autocorrelation function and PSD.

# PROCEDURE

●	Refer Algorithms and write code for the experiment.

●	Open SCILAB in System

●	Type your code in New Editor

●	Save the file

●	Execute the code

●	If any Error, correct it in code and execute again

●	Verify the generated waveform using Tabulation and Model Waveform



PROGRAM:
```
clc
clear all; 
t=0:0.01:2*3.14;
x=6*sin(6*t);
subplot(3,2,1); 
plot(x); 
au=xcorr(x,x); 
subplot(3,2,2); 
plot(au); 
v=fft(au); 
subplot(3,2,3);
plot(abs(v)); 
fw = fft(x);
subplot(3,2,4);
plot(real(fw),imag(fw));
fw2=(abs(fw)).^2;
subplot(3,2,5); 
plot(fw2);

```
# OUTPUT:
<img width="1363" height="757" alt="exp-7 out" src="https://github.com/user-attachments/assets/5185eda5-7c27-4680-88d9-fe1aaf0d1e0a" />





# RESULT:
Thus the Autocorrelation and PSD are executed in Scilab and output is verified. 
