# Paramètres Mzmine (Version 4.8.30) : 

## Mass detection MS1:
Retention time: Autorage
MS level filter: MS1, Level=1
Polarity: any
Spectrum type: Any
Scan type: All scan types
Mass detector: Centroid
Noise level: 1.0E5

## Mass detection MS2: 
Retention time: Autorage
MS level filter: MS2, Level=2
Polarity: Any
Spectrum type: Any
Scan type: All scan types
Mass detector: Centroid
Noise level: 1.0E2

## FTMS shoulder peaks filter: 
Mass resolution: 70,000
Peak model function: Lorentzian extended

## Chromatogram builder:
Retention time: Autorage
MS level filter: MS1, Level=1
Polarity: Any
Spectrum type: Any
Minimum consecutive scan: 4
Minimum intensity for consecutive scan: 3.0E5
Minimum absolute height: 1.0E6
m/z tolerence : 0.0010 m/z or 5.0 ppm
Local minimum feature resolver: 
Original feature list: KEEP
MS1 to MS2 precursor tolerance (m/z): 0.0100 m/z or 10.0 ppm
Retention time filter: use feature edges
Minimum relative feature height: 25.0%
Minimum required signals: 1
Minimum detections in IMS dimension: 2
Dimension: Retention time
Chromatographic threshold: 75.0%
Minimum search range RT/Mobility: 0.100
Minimum relative height: 0.0%
Minimum absolute height: 1.0E5
Min ratio of peak top/edge: 5.00
Peak duration range: 0.00 – 2.00
Minimum scans (data points): 3

## Group MS2 scans with features: 
MS1 to MS2 precursor tolerance (m/z) : 0.0300 m/z or 5.0 ppm
Retention time filter: use tolerance: 0.20 minutes
Minimum required signals: 1
Minimum detections in IMS dimensions: 2

## 13C isotopes filter: 
m/z tolerance: 0.0010 m/z or 5.0 ppm
Retention time tolerance: 0.03 minutes
Maximum charge: 2
Representative isotope: Lowest m/z
Select Never remove feature with MS2
riginal feature list : KEEP

## Join aligner: 
m/z tolerance: 0.005 m/z or 5.0 ppm
Weight for m/z: 1
Retention time tolerance : 0.10 minutes
Weight for RT :1
Mobility weight: 1.000
Original feature list: KEEP

## Feature finder: 
Intensity tolerance :10.0 %
m/z tolerance: 0.0010 m/z or 5.0 ppm
Retention time tolerance: 0.05 minutes
Original feature list: KEEP

## Duplicate peak filter: 
Filter mode: NEW AVERAGE
m/z tolerance: 0.0010 m/z or 5.0 ppm
RT tolerance: 0.10 minutes
Original feature list: KEEP

## Feature lists rows filter: 
Parameter: No parameters defined
Keep or remove rows: keep rows that match all criteria
Select: Feature with MS2 scan, Never remove annotated rows, Reset the feature number ID

## Export CSV (legacy MZmine 2):
Export common elements : Export row ID, Export row identity (all IDs), Export row identity (main ID), Export row m/z, Export row retention time 
Export data files elements : peak area
Identification separator : |
Filter rows : all

## Export molecular networking files (e.g., GNPS, FBMN, IIMN….)
Filter rows: only with MS2
Merge & select fragments scans: Merged (simple)
Presets: single scan: Merged across energies
Merging m/z tolerance: 0.1000 m/z or 25.0 ppm
Intensity normalization: No normalization
Feature intensity: Area
CVS export: SIMPLE