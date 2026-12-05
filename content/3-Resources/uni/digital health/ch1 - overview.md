---
title: overview
draft: false
tags:
date: 2026-11-25
description: digital health introduction
---
# Digital Health

points to note for the class and exam:
- no recordings -> need to attend classes
- has SL (1 ex a week need to submit)
- 60 mins written exam in mid Feb 2027
- logical q - match, fill in the blanks, T/F etc

# Introduction:

- related areas - telemed, ai in med, mobile health, medical info, public health

1. medical data - any single observation of a patient is defined by 4 elements:
	- patient
	- observed parameter
	- value of the parameter
	- time

2. types of medical data:
	- narrative, text, coding - diagnosis, conditions
	- numerical - lab tests eg. blood test, vitals
	- recorded signals - timeseries eg. ECG
	- images - eg. radiology images, sketchese

3. Genome x Exposome = Phenome

	- **Genome**: your genes and DNA. It's fixed and inherited.
	- **Exposome**: everything you're exposed to over your lifetime, such as pollution, diet, work and lifestyle. It changes over time.
	- **Phenome**: what you can actually observe about a person, like traits, health state and disease. It comes from the genome interacting with the exposome.
	- **Behaviourome**: your behaviour patterns, like activity, sleep and routines. It's part of the exposome side, and it's what mobile devices and wearables can measure.
	
	2 people with the same genes can end up with different health outcomes because their environment and behaviour differ. That's why digital health collects behavioural and environmental data alongside clinical data.

4. Digital Health integrates continuous, multi-modal medical and behavioral data to enable personalized and data-driven healthcare decisions.

5. methodological principles of digital health:
	- multi-domain, continuous data sources
	- AI, context awareness
	- digital biomarkers, digital health twins
	- medical guidance and decision support

6. AI tasks - patterns spotting, image analysis, 3D reconstruction, symptom tracking, data mining, COPD analysis 

7. Context awareness means that a system:
	- understands the situation of the user
	- uses this information to adapt its behavior or outputs

### What context awareness means

A context-aware system does two things:

1. **It works out the user's situation.** Is the person sleeping, running or sitting at a desk? At home or in hospital? Stressed or relaxed?
2. **It changes what it does based on that.**

The usual exam example: a heart rate of 140 bpm is normal while jogging but alarming while asleep. A system without context awareness would raise an alarm in both cases. A context-aware system first checks what the person is doing, then decides whether to alarm. The data is the same, but the situation changes what it means.


### The three properties of a context-aware system

These come from Steve Mann's definition of a wearable computer (slide 50). The idea is that the system works alongside you in daily life, not as a tool you have to sit down and operate.

**1. Unmonopolising / unrestrictive: you can do other things while using it.**  
The system shouldn't take up your attention or your hands. A smartwatch tracking your heart rate while you walk, cook or work is unmonopolising. A device you have to hold and keep looking at is not.

**2. Attentive / communicative: it keeps watching the environment.**  
The system senses all the time, so it notices things you wouldn't. It "augments perception": it extends your senses. A fall detector that notices an elderly person has fallen and calls for help is attentive. So is a watch that spots an irregular heartbeat you didn't feel.

**3. Controllable / observable: you stay in the control loop, and it's transparent.**  
You can see what it's doing and why, and you can step in. If an insulin app suggests a dose, the patient or doctor should be able to see the reason (for example, "glucose rising after a meal") and override it. A black box that acts without explanation fails this property. In healthcare this matters for trust and safety, and it's the same idea as explainable AI in Ch-4.

The three properties answer three questions:

- **Unmonopolising:** does it get in my way? (No.)
- **Attentive:** does it pay attention for me? (Yes.)
- **Controllable:** can I see it and stop it? (Yes.)

















## Links:

202610191204
