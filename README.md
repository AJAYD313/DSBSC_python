# DSBSC_python
# DSBSC-using-Python
# AIM:
To implement and analyze DSBSC using Python's NumPy and Matplotlib libraries.

# EQUIPMENTS REQUIRED
Software: Python with NumPy and Matplotlib libraries
Hardware: Personal Computer
# Algorithm:
Initialize Parameters: Set the values for carrier frequency, message frequency, sampling frequency, and frequency deviation.
Generate Time Axis: Create a time vector for the signal duration.
Generate Message Signal: Define the message signal as a cosine wave.
Compute the Integral of the Message Signal: Calculate the integral of the message signal over time.
Generate DSBSC Signal: Apply the DSBSC formula to obtain the modulated signal.
Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.
# Program
import numpy as np
import matplotlib.pyplot as plt

fm=10
fc=100
Am=1
Ac=1
t=np.linspace(0,1,5000)

m=Am*np.sin(2*np.pi*fm*t)
c=Ac*np.sin(2*np.pi*fc*t)
dsbsc=m*c

plt.plot(t,dsbsc)
plt.title("DSBSC Signal")
plt.show()

# Output Graph
<img width="554" height="413" alt="dsb" src="https://github.com/user-attachments/assets/7d5e2df9-a06d-47aa-8b4e-b798f195045a" />

# Tablular Column
![WhatsApp Image 2025-12-04 at 11 51 35_c083d5e0](https://github.com/user-attachments/assets/646c6061-6d65-4ea8-9b8a-bba5e7554e85)


# Result
Thus the DSB-SC-AM Modulation is generated using python.

