RespiRate is designed to use raw ECG data from [MC10's](https://www.mc10inc.com/) BioStampRC ®️ sensors, however data from any source can be used as long as it is in the correct format.

The format for raw data is a **.csv** file that has a column of timestamps with a header (ie 1 row that does not get imported), and a second column with the associated voltage readings at the timestamps.  BioStampRC ®️  units for time are **ms** and for voltage are **V** though the time units are more important, as during the import process the timestamps are divided by 1000 to obtain seconds.

![Raw data](https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Images/raw_data_txt.PNG)

Additionally, BioStampRC ®️  provides an annotation file that contains timestamps of events occurring.  This allows separation of the raw signal into smaller chunks where the subject was performing activities of interest.  The format for these files is shown below.
![Annotations structure](https://github.com/M-SenseResearchGroup/RespiratoryRateEstimation/blob/Development/Images/raw_annotations.PNG)

Only columns 3, 4, and 5 are important for segmenting data, but the values must be in those specific columns.