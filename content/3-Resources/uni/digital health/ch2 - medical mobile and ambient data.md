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
		
- **three types of mobile data**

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

- ambient data
	- **Ambient data** is collected from the **surrounding environment** where people live, work or move. The sensor is **not worn on the body** but built into the environment: smart homes, smart buildings, cities and public spaces, IoT infrastructure.
	- types - physical quantities, activity data, behavioural data, user state data

|Type|Example|Plain words|
|---|---|---|
|Physical quantities|Temperature, humidity, pollution, oxygen|What the air and room are like|
|Activity data|Cooking, working at the desk|What the person is doing, seen by room sensors|
|Behavioural data|Eating schedules, meal types|Patterns of behaviour over time|
|User state data|Stress level|How the person is, e.g. from a camera or voice in the room|

**The three characteristics:**

1. Measured by sensors **mounted in buildings or the field**
2. Uses **IoT devices and cloud infrastructure**
3. **Continuous** measurement

**Examples:**
- **Air quality:** the WHO links an estimated 4.2 million premature deaths worldwide to ambient air pollution. This is the exposome being measured by the environment.
- **Smart kitchen** (FoodieFooderson, a conversational agent): it observes cooking and eating behaviour.
- **Smart home sensors** for elderly people: slide 39's "mind the gap" point is that mobile and ambient data are missing exactly where older people need monitoring most.

### Mobile vs ambient: the comparison to learn

|                     | Mobile                                                             | Ambient                                                    |
| ------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------- |
| Where the sensor is | **On the body**                                                    | **In the environment** (building or field)                 |
| Infrastructure      | **On-body device** (phone, watch) as intermediary and preprocessor | **IoT devices + cloud**                                    |
| Continuous?         | Yes                                                                | Yes                                                        |
| Data types          | Physical quantities, activity, user state                          | Physical quantities, activity, **behavioural**, user state |
The 3 scopes of data:
- medical data - collected in clinical settings
- hospital ambient data - sensors in the hospital itself e.g. tracking surgical workflow in the OR 
- mobile ambient data - daily life outside hospital

![[Pasted image 20261208150547.png]]

observe the patient at every level → collect it with sensors → fuse it → analyse it for decisions, discovery and disease models.

- integration principles
**The problem:** data is created **independently** by different stakeholders, for example in different EMRs. Each system has its own **database schema**, limited interfaces, and many people controlling it. Hospital A's lab system and hospital B's don't speak the same language.

**The goal of data integration:** tie the different sources together under **one common schema**, giving a higher-level abstraction.

**How it works (the diagram):**

- A **query** goes to a **mediated schema**: a single shared "view" on top of everything.
- **Semantic mapping** translates between the mediated schema and each underlying database (DB1, DB2, DB3). For example, it knows that "creatinine" in DB1 and "CREA_S" in DB2 mean the same thing.
- The user asks one question and gets an answer from all the databases without knowing they're different.

![[Pasted image 20261208150822.png|380]]

**The three kinds of independence the user gets:**

1. **Source and location**: you don't need to know where the data is stored.
2. **Data model and syntax**: you don't need to know each database's format.
3. **Semantic variations**: differences in naming and meaning are handled for you.

Semantic mapping and interoperability are the reasons standards like FHIR exist.

- Balancing data collection and value

| Stakeholder                   | Value                                                                                                                | Concerns                                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Clinicians**                | Better diagnosis, personalised treatment, monitoring treatment response, evidence-based practice                     | Data reliability, **data overload vs actionable insights**, integration with current systems, privacy and consent     |
| **Patients**                  | Informed decisions, **empowerment and self-management**, communication with providers, access to new treatments      | Privacy and misuse, **over-monitoring leading to anxiety**, understanding complex data, **digital literacy barriers** |
| **Insurance**                 | Risk assessment, **fraud detection**, cost savings through early detection, tailored insurance plans                 | **Discrimination based on data**, reliability, ethics, regulation                                                     |
| **Regulators and government** | Population health monitoring, policy from real-world data, quality standards, **responding to public health crises** | Ethical oversight, **individual rights vs public health**, equitable representation, misuse by authorities            |
| **Researchers and pharma**    | **Faster drug discovery**, real-world evidence, **patient recruitment for trials**, drug safety monitoring           | Data quality, **consent for research use**, **bias in datasets**, ethics                                              |
**Distinctive concerns that point to one stakeholder:**

- "Data overload" → clinicians
- "Anxiety" or "digital literacy" → patients
- "Discrimination" or "fraud detection" → insurance
- "Public health crisis" or "individual rights" → government
- "Trial recruitment" or "dataset bias" → researchers and pharma

- mechanisms to increase data privacy and security

|Group|Mechanisms|Logic|
|---|---|---|
|**Technical**|Encryption, access control, auditing and monitoring, anonymisation, secure storage, network security|Implemented in **technology**|
|**Administrative**|Security training, software updates and patching, risk management|**Organisational processes** and people|
|**Legal and regulatory**|Compliance with standards and regulations (GDPR, HIPAA, ISO)|**Laws and standards**|

"Give one technical, one administrative and one legal mechanism."

The 10 mechanisms and their examples

**1. Data encryption:** makes data unreadable to anyone without the key.

- At rest: encrypted hard drives and databases.
- In transit: **SSL/TLS** (the "https" lock in your browser).

**2. Data access control:** only authorised people see specific data.

- **Role-based access control (RBAC):** access by job role. A nurse sees vital signs but not billing; an admin sees billing but not diagnoses.
- **Access control lists (ACLs):** a list per resource of which users or groups may access it.
- **Data use agreements (DUAs):** **contracts** saying how a third party may use the data. Note that this one is a legal tool, even though it sits under access control.

**3. Regular auditing and monitoring:** watching who does what.

- **Logging:** recording every access and change, so you can check afterwards who opened which patient record.
- **Intrusion detection system (IDS):** automatically watches for attacks or policy violations.
- **Incident response plan:** a prepared plan for **what to do when a breach happens**.

The slides' breach example: in 2015, attackers used **one stolen username and password**, stayed undetected for **19 days**, and affected **3.9 million patients**. Better monitoring would have caught them sooner.

**4. Anonymisation and de-identification.** Learn the four techniques, because they're easy to confuse:

|Technique|What it does|Example|Reversible?|
|---|---|---|---|
|**Pseudonymisation**|Replaces names with random IDs|"Max Müller" → "P-4821"|**Yes**, with the key table|
|**Tokenisation**|Replaces sensitive values with placeholders|Insurance number → "TKN_93XA"|Yes, via the token vault|
|**Generalisation**|Makes data less precise|Age 34 → "30–40"; full postcode → first 2 digits|No|
|**Data masking**|Hides parts of the data|Phone "0761 ****89"|Usually no|

The key exam distinction:

- **Pseudonymised** data can be linked back to the person with a key, so under GDPR it is **still personal data**.
- **Truly anonymised** data can't be re-identified, so GDPR no longer applies to it.

The mock asked: _What is the purpose of anonymisation or pseudonymisation?_ Answer: **to protect patient privacy and ensure GDPR compliance**, while still letting the data be used for research.

**5. Secure data storage:** protecting the keys and the hardware.

- **TPM (Trusted Platform Module):** a chip **inside a device** (e.g. your laptop) that stores its encryption keys.
- **HSM (Hardware Security Module):** a **separate physical device** that guards digital keys for strong authentication, used in hospital data centres.
- The difference: a TPM is built into one machine; an HSM is a dedicated security appliance.

**6. Network security**

- **Firewall:** filters traffic in and out according to rules.
- **VPN:** a secure tunnel over an insecure network, e.g. a doctor connecting from home.
- **Network segmentation:** splits the network into subnetworks. Medical devices sit on a separate network from guest Wi-Fi, so an attacker on one can't reach the other.

**7. Security training and awareness:** regular staff training, and **phishing tests**, which are fake phishing emails sent to check whether staff click. Humans are the weakest link, as the stolen-password breach showed.

**8. Regular software updates and patching:** keep everything up to date, **especially EHR systems**, and patch known vulnerabilities quickly.

**9. Compliance with standards and regulations:**

- **HIPAA:** **US** law protecting medical information.
- **GDPR:** **EU** data protection law.
- **ISO/IEC 27001:** an **international standard** for information security management systems. It's a certifiable standard, not a law.

Trap: HIPAA is US and GDPR is EU. Don't mix them up.

**10. Risk management:** find, assess and reduce risks **before** something happens. It's proactive, unlike incident response, which is reactive. The slides add **making sure third-party vendors follow security standards**, plus regular security assessments.









## Links:

202611291657
