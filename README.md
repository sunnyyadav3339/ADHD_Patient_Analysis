# Attention Deficit Hyperactivity Disorder (ADHD) EEG Data Analysis

## Project Overview
This repository contains an exploratory data analysis of Electroencephalogram (EEG) recordings to study Attention Deficit Hyperactivity Disorder (ADHD) in children. Using time-frequency analysis and Power Spectral Density (PSD) comparisons, the project aims to identify distinct neural patterns that differentiate children with ADHD from healthy controls.

## Dataset Description
* **Source**: Shahed University ADHD Dataset (publicly available via IEEE).
* **Subjects**: 61 children diagnosed with ADHD (based on DSM-IV criteria) and 60 healthy controls (boys and girls, ages 7-12). 
* **Task Setup**: Data was recorded while the subjects performed a cognitive visual attention task. Participants were shown a series of images containing a random number of cartoon characters (between 5 and 16) and were asked to count them.
* **Technical Specifications**:
  * **Channels**: 19 EEG channels (Fp1, Fp2, F3, F4, C3, C4, P3, P4, O1, O2, F7, F8, T3, T4, T5, T6, Fz, Cz, Pz) placed according to the international 10-20 system, with A1 and A2 reference electrodes on the earlobes.
  * **Sampling Frequency**: 128 Hz.
  * **Structure**: CSV format (`adhdata.csv`) mapping time samples to channel amplitudes, along with patient ID and clinical classification (`ADHD` or `Control`).

## Data Analysis & Processing Methodology
1. **Data Loading & Windowing**: Extracted 10-second windows (1280 samples) of raw EEG data for targeted processing.
2. **Noise Reduction & Filtering**: 
   * The raw signals contained significant 50 Hz power line interference and other artifacts.
   * Applied Fast Fourier Transform (FFT) to analyze the frequency spectrum.
   * Utilized **bandpass and notch filters (50Hz)** to isolate the true neural signals and remove environmental noise.
3. **Time-Frequency Analysis (Spectrograms)**: 
   * Generated spectrograms to visualize the distribution of signal energy across different frequencies over time. 
   * This approach effectively bridges the gap between pure time-domain and frequency-domain analyses, tracking how brainwaves fluctuate during the counting task.
4. **Group Averaging & PSD Comparison**: 
   * Averaged the filtered signals across the ADHD and Control groups for specific frontal channels (e.g., Fp1, Fp2, F3).
   * Compared Power Spectral Density (PSD) peaks to establish general energy distribution trends between the two classes.

## Key Findings
* **Theta vs. Beta Waves**: The ADHD group exhibited significantly higher activity in "slow" brainwaves (**Theta** band). This suggests that the ADHD brain frequently enters a daydreaming or idling state, even when actively prompted by a visual task.
* **Focus Indicators**: Conversely, the Control group showed stronger activity in "fast" brainwaves (**Beta** band), which is a neurophysiological correlate of active engagement and steady focus.
* **Brainwave Stability**: Spectrograms and raw time-series plots revealed that ADHD subjects experienced sudden spikes and flickering neural activity, whereas control subjects maintained much steadier, continuous brain engagement. 

## Next Steps / Future Work
* **Machine Learning Integration**: Because the processed spectrogram images distinctly capture the differences between the two groups, these visual features can be used to train a **Convolutional Neural Network (CNN)** for the automated classification and diagnosis of ADHD patients.

## Repository Contents
* `Time_frequency_ADHD.ipynb`: The primary Jupyter/Colab Notebook containing the Python code for data loading, signal preprocessing, filtering, FFT, and spectrogram generation.
* `Report.pdf`: A comprehensive document outlining the analytical approach, detailed visual comparisons (time-series, PSD, and Spectrograms), and clinical findings.
