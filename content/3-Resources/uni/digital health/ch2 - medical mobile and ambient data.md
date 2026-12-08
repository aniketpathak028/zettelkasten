---
title: medical, mobile and ambient data
draft: false
tags:
  - digital-health
date: 2026-12-06
description: medical mobile and ambient data
---
# medical, mobile and ambient data

- types of data - medical, ambient and mobile data
- balancing data collection and value
- mechanisms to increase data sec and privacy

1. 4 omics:
	- DNA -> proteins -> metabolities
	- Genomics - all your genes (DNA) or blueprint
	- Proteomics - proteins (workers built from blueprint)
	- Metabolomics - metabolites (small molecules from the body's chemical process - byproduct)
	- Exposomics - everything we are exposed to over our lifetime and its effects on health ex- air pollution, smoking, stress etc
	
	- "-omics" means studying something **at large scale, all at once**: all genes, all proteins, all metabolites. Measuring one protein is a lab test, not proteomics.
	- Exposomics is the odd one out. It's about **environmental exposure**, not a molecule in the body.
	- Proteomics is **proteins**; metabolomics is **small molecules and chemical processes**. Mass spectrometry is the tool used for both.

1. medical data collection:
	- medical devices, imaging, ECG, Blood test, patient questionnaire, genomic sequencing, mistakes, and artifacts
	- file formats
		- DICOM - std format for medical imaging, each image contains medtadata about patient, device, date etc which is xml based
		- FHIR - std to exchange health data between systems built from resources such as Patient, Observation and Medication

2. Mobile data:
	- **Mobile data** is health-related data collected with **personal, on-body or portable devices**, usually **outside the clinic**: smartphones, smartwatches, smart rings, wearables.
	- 3 characteristics:
		- **Measured on the body**
		- **An on-body computing device acts as intermediary and data preprocessor.** The phone or watch collects the raw signals and processes them before sending them on.
		- **Continuous measurement**
		
**three types of mobile data**

| Type                | Example               |
| ------------------- | --------------------- |
| Physical quantities | Body temperature, PPM |
| Activity data       | Running, cycling      |
| User state data     | Stress level, arousal |

- Sensors → signal processing → health hubs → cloud support → visualisation UI
- Using a smartwatch as the example:
	- **Sensors**: the optical heart-rate sensor and accelerometer record raw signals.
	- **Signal processing**: the watch filters the noise and works out values such as beats per minute.
	- **Health hub**: a central collection point on your phone, such as Apple Health or Google Fit, which gathers data from several devices.
	- **Cloud support**: storage and heavier analysis on servers. Data from many users can be combined there.
	- **Visualisation UI**: the app screen where you or your doctor see the charts.

- example of mobile data - sleep detection, HRV4-Training, GastroDigitalShirt, Smart Glasses, Smart Shoes

- medical vs mobile data

| Medical data                    | Mobile data                        | Why it matters                                                                                                   |
| ------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Collected in hospitals and labs | Collected in daily life            | Real-life behaviour, not clinic behaviour. Blood pressure is often higher at the doctor's ("white coat effect"). |
| Episodic                        | Continuous                         | Catches changes between visits                                                                                   |
| Clinician-driven                | Patient-driven                     | The patient wears and charges the device, so adherence and missing data become problems                          |
| Highly regulated devices        | Consumer and medical-grade devices | Consumer devices are less accurate and less validated.                                                           |

- Continuous mobile data shows the patient's actual condition over time instead of sparse reports at visits, so changes are detected early and care becomes preventive rather than reactive.

- four benefits come from:
	1. Captures **real-life behaviour**
	2. Enables **continuous monitoring**
	3. Detects changes **between doctor visits**
	4. Enables **early detection and prevention**

- time series data processing (Sampling -> Data Aggregation -> Feature Engineering -> Data Compression -> Data cleaning preprocessing)
	1. **Sampling**: select a **fraction** of the data to reduce volume, using random, stratified or systematic sampling.
	2. **Data aggregation**: combine data over intervals, e.g. hourly averages, so there are fewer individual measurements.
	3. **Feature engineering**: turn raw data into useful features, e.g. average heart rate over a period, or peaks per minute.
	4. **Data compression**: reduce dimensions, e.g. with **PCA**.
	5. **Data cleaning and preprocessing**: remove irrelevant or redundant data.





















## Links:

202611291657
