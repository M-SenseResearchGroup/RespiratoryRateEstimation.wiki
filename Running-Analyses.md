Once data has been loaded into RespiRate, the analysis can be run.  This can be run step by step, or all at once.

Before running the analysis, check the settings and determine if any need to be changed for the specific data or use.  There are two different settings dialogs; Filter settings, for all the filtering before searching for the R-peaks in the ECG, and settings for R-peak detection, and methods used to extract respiratory rate estimates.

![Settings windows](https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Images/settings.PNG)

The default values are pulled from the Pan & Tompkins papers, and the Charlton paper.

Once the correct settings are applied for the input data, the analysis can be run.  

***
* ![Run all](https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/arrow-continue.png)  Run all the analysis in order, without running each individually.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/no_low_freq.png" width="48">  Eliminate low frequencies in the ECG data.  This applies a forwards-backwards ([scipy.stats.filtfilt](https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.signal.filtfilt.html)) high-pass digital filter with the cutoff and order set in filter settings.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/no_high_freq.png" width="48"> Eliminate very high frequencies in the ECG data.  This applies a forwards-backwards low-pass digital filter with the cutoff and order set in filter settings.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/no_mains_freq.png" width="48"> Eliminate mains (ambient electrical) frequencies in the ECG data.  This applies a forwards-backwards IIR notch filter with the critical frequency and quality set in filter settings.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/lead_inv.png" width="48"> This checks for lead inversion, and will flip the signal if it determines that the majority of the major peaks appear to be upside down (ie R-peaks are low points).

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/no_subcardiac_freq.png" width="48">  Eliminate sub-cardiac frequencies in the ECG data.  This applies a forwards-backwards high-pass digital filter with the cutoff and order set in filter settings.  Similar to the elimination of low frequencies, but ensures that anything less than physically possible is excluded.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/der_filter.png" width="48"> Implement a derivative filter, which obtains the derivative of the ECG signal, in order to determine locations of maximum slopes in the ECG signal.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/mov_avg.png" width="48">  Implement a moving average filter, which averages the ECG derivative values to obtain locations of major peaks (R-peaks).  Length of the moving average in **ms** is set in filter settings dialog.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/r_pks.png" width="48"> Detect R-peaks.  This searches for prominent points between points of maximum positive and negative slope, in locations with major peaks as determined by the moving average signal.  Search-backs and checks will also occur if either of the lower or upper physiological limits on R-peak timings are exceeded.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/rr_param.png" width="48">  Calculate the parameters needed to estimate respiratory rate.  These are bandwidth, amplitude, and frequency modulation in the R-peaks.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/count.png" width="48">  Perform count method set in the settings dialog.  This counts (either original or advanced implementation) the number of estimated breaths occurring in the respiratory rate parameter data.  For more information on the count methods, see the Charlton paper.  Staying on advanced count method is recommended.

* <img src="https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Icons/fuse.png" width="48">  Fuse the estimates of respiratory rate from the three different parameters (BW, AM, FM) together.  If set not to do this in the settings dialog, it will not occur if **Run All** is used.  Otherwise the estimates will be averaged.  Additionally, the standard deviation of the estimate will be stored, and can be viewed in the plot of the **Fused Respiratory Rate** with area coloring of the standard deviation.  Blue area shading indicates standard deviations of less than 4 beats per minute (BPM), while red indicates greater than 4 BPM.