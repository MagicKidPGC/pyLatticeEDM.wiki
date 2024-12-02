# Road map
## Test the duration scan python files on 3 different data files
This test needs to compare the values of each data point between the results from this pythonScript and the mathematica notebook we inherited.
## Transfer old features from the Mathematia notebook to the python library
1. We will need to be able to visualise the averaged TOF.
2. We will need to be able to obtain the spectrum, which is a gated TOF as a function of wavemeter readings/TCL setpoint.
## Develop new features
1. We will fit the population relaxation time, $$\tau$$, to characterise the $$e^{-1}$$ timescale. 
2. Interprete the relaxation time, $$\tau$$, as scattering rate assuming some survival propability for a various senarios: $$v_0$$, $$v_0  v_1$$, $$v_0 v_1 v_2$$, $$v_0 v_1 v_2 v_3$$