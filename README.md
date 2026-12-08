# IIR-FILTER-DESIGN

# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV IIR FILTER USING BILINEAR TRANSFORMATION

# AIM: 

# To a design of low pass Chebyshev IIR filter using Bilinear Transformation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```

clc;
clear;
close;

// Input Specifications
wp = input('Enter the pass band frequency (Radians) = ');
ws = input('Enter the stop band frequency (Radians) = ');
alphap = input('Enter the pass band attenuation (dB) = ');
alphas = input('Enter the stop band attenuation (dB) = ');
T = input('Enter the Value of sampling Time = ');

// Pre-warping - Bilinear Transformation
omegap = (2/T)*tan(wp/2);
disp(omegap, 'omegap = ');

omegas = (2/T)*tan(ws/2);
disp(omegas, 'omegas = ');

// Order of the Filter
N = acosh(sqrt(((10^(0.1*alphas))-1) / ((10^(0.1*alphap))-1))) / (acosh(omegas/omegap));

disp(N, 'N = ');

N = ceil(N);
disp(N, 'Round off value of N = ');

// Cut-off Frequency
omegac = omegap / (((10^(0.1*alphap))-1)^(1/(2*N)));
disp(omegac, 'omegac = ');

// Epsilon Calculation
Epsilon = sqrt((10^(0.1*alphap))-1);
disp(Epsilon, 'Epsilon = ');

// Poles and Gain Calculation
[pols, gn] = zpch1(N, Epsilon, omegap);

disp(gn, 'Gain');
disp(pols, 'Poles');

// Analog Low Pass Chebyshev Filter Transfer Function
hs = poly(gn, 's', 'coeff') / real(poly(pols, 's'));

disp(hs, 'Analog Low Pass Chebyshev Filter Transfer Function');

// Bilinear Transformation
z = poly(0, 'z');

Hz = horner(hs, (2/T)*((z-1)/(z+1)));

disp(Hz, 'Digital LPF Transfer Function H(Z) = ');

// Frequency Response
HW = frmag(Hz, 512);

// Plotting Frequency Response
w = 0:%pi/511:%pi;

plot(w/%pi, abs(HW));
xlabel('Normalized Digital Frequency w');
ylabel('Magnitude');
title('Frequency Response of Chebyshev IIR LPF');
```

# MANUAL CALCULATION:

<img width="990" height="1599" alt="image" src="https://github.com/user-attachments/assets/92dfb5b3-e072-43b3-86ba-621eb53d067d" />

<img width="923" height="1600" alt="image" src="https://github.com/user-attachments/assets/014ca67c-d388-4d27-a4e6-730f1887d100" />

<img width="980" height="1600" alt="image" src="https://github.com/user-attachments/assets/7cf2c114-bba6-474b-8d3b-7e4f79102118" />

<img width="962" height="1600" alt="image" src="https://github.com/user-attachments/assets/a2b2ebce-277f-495e-b58b-187e8571d02b" />

<img width="1600" height="1519" alt="image" src="https://github.com/user-attachments/assets/2cbefb2c-12d9-454c-b1ff-e5b5b597e574" />


# OUTPUT: 

<img width="1600" height="889" alt="image" src="https://github.com/user-attachments/assets/80154fe2-114a-4938-b3fc-e863ce536770" />


# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
