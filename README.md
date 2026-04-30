# seismic response monitoring system

real-time structural health monitoring system using an ADXL345 tri-axial MEMS 
accelerometer interfaced with NI myRIO, implemented in LabVIEW.

## overview

this system captures vibration patterns that buildings exhibit under seismic 
loading in real time, performs FFT-based spectral analysis to identify dominant 
frequency components and natural frequencies to reveal indications of structural
integrity.

## hardware

- ADXL345 tri-axial MEMS accelerometer (I2C, ±16g, full-resolution mode)
- NI myRIO-1900
- LabVIEW

## working

1. the ADXL345 is configured over I2C at 100 Hz output rate with interrupt-driven 
   data acquisition
2. raw 16-bit readings are converted to physical acceleration (scale: 3.9 mg/LSB)
3. z-axis dc offset (1g gravity) is subtracted to isolate dynamic components
4. a 512-point FFT is computed on 1024-sample buffers → frequency resolution of 
   0.195 Hz
5. live front panel displays time-domain waveforms (x/y/z), rms, peak acceleration, 
   and FFT spectrum

## results

- captured transient vibration events from controlled impulses and external vibration
  sources
- response time <10 ms
- amplitude resolution: 3.9 mg, frequency resolution: 0.195 Hz
- rms: 0.57g, peak: 0.67g during impact tests

## limitations

- no onboard data logging or wireless transmission
- ±16g range reduces sensitivity for micro-vibrations
- validated for educational use, not against reference-grade seismometers
