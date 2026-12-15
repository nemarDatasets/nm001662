[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001662-blue)](https://doi.org/10.82901/nemar.nm001662)

# Lower complexity of motor primitives ensures robust control of high-speed human locomotion

This derivative contains the device-filtered legacy RAW_EMG surface electromyography recordings from 30 participants performing treadmill walking and running: 180 recordings, 12 channels each, acquired at 2000 Hz according to the paper, with deposited timestamp grids at 2000 Hz (P01–P15) and 1000 Hz (P16–P30).

## Source and scope

Pinned source: https://doi.org/10.5281/zenodo.6655814 (record 6655814, version index 3), licensed CC-BY-4.0. All 180 trials in RAW_EMG.RData are converted. The source documents this as its legacy 12-muscle representation, consistent with the linked paper. RAW_DATA.RData is omitted: it is an alternative representation documented with 13 muscles, including gluteus medius, and is not part of this conversion. CYCLE_TIMES.RData is omitted because a source stance interval extends beyond the corresponding legacy recording duration; no time alignment is inferred. FILT_EMG.RData, HFD.RData and SYNS.RData are omitted derived analysis products. metadata.RData and metadata.dat are omitted demographic tables. muscle_synergies.R is omitted analysis code. No native R archives are included.

The source states 30 participants and 180 trials; the converted tree contains 30 participant labels and 180 BDF recordings. The source's newer 13-muscle representation is distinct from the selected 12-muscle legacy file. No participant demographic values are redistributed.

## Signals and labels

The upstream acquisition device band-pass filtered signals at 10–500 Hz. The source time column documents seconds; its median sample intervals establish the deposited sampling rates. Timestamp rounding differs from the uniform sampling grid by less than 6 microseconds. The source does not explain the second cohort's difference from the paper's 2000 Hz acquisition rate. The deposited legacy raw signals were converted without further filtering or resampling to 24-bit BDF. Conversion quantizes values; original sample counts are preserved. Header-measured total duration is 1.342861111 hours. Amplitude units are undocumented in the inspected source record, code and paper, so BDF physical dimensions and channels.tsv units are n/a; source numeric values are preserved apart from BDF quantization.

Task walking corresponds to upstream W; running corresponds to R. The acq-speed labels preserve upstream speed codes in tenths of metres per second. Subject labels preserve upstream participant codes. Each channel label is the upstream muscle abbreviation: MA gluteus maximus, FL tensor fasciae latae, RF rectus femoris, VM vastus medialis, VL vastus lateralis, ST semitendinosus, BF biceps femoris, TA tibialis anterior, PL peroneus longus, GM gastrocnemius medialis, GL gastrocnemius lateralis, SO soleus. All channels are right-side surface EMG. No gait-cycle events are included in this initial conversion.

## Ethics and privacy

This study was reviewed and approved by the Ethics Committees of the Humboldt-Universität zu Berlin and Osaka University of Health and Sport Sciences.

This statement is quoted exactly from the dataset's paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC7610320/. BDF patient and recording fields are unspecified; source calendar dates and participant demographics are not included.

## License

Creative Commons Attribution 4.0 International (CC-BY-4.0): https://creativecommons.org/licenses/by/4.0/legalcode
