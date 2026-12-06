---
title: digital health overview
draft: false
tags:
  - digital-health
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

artifact: https://claude.ai/artifact/HXHd7uBDtPhysm6co8mpCq#3cfede20-b876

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

8. A context-aware system does two things:
	1. **It works out the user's situation.** Is the person sleeping, running or sitting at a desk? At home or in hospital? Stressed or relaxed?
	2. **It changes what it does based on that.**

	The usual exam example: a heart rate of 140 bpm is normal while jogging but alarming while asleep. A system without context awareness would raise an alarm in both cases. A context-aware system first checks what the person is doing, then decides whether to alarm. The data is the same, but the situation changes what it means.

9. The three properties of a context-aware system

	These come from Steve Mann's definition of a wearable computer. The idea is that the system works alongside you in daily life, not as a tool you have to sit down and operate.
	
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

10. The two key problems

	Think of a person as having a huge hidden "true state": their mood, stress, fatigue, what they're doing, whether they're getting ill, and so on. The system wants to know this state, but it can't see it directly.

	**1. Most of the world is unobservable.**  
	Out of all the variables that describe a person's situation, only a tiny fraction can be measured at all. No sensor reads "stress" or "loneliness" directly. In the slide's notation, the full state X(t) has N variables, but only N′ of them are observable, and N′ ≪ N.
	
	**2. Measurements are noisy and incomplete.**  
	Even for what you can measure, the sensors catch only a small part of it, and that part is imperfect:

	- **Noisy:** a wrist heart-rate sensor gives wrong readings when the strap is loose or the arm moves a lot.
	- **Incomplete:** the watch is charging, the phone is in a drawer, GPS drops out indoors.

	In notation, only M′ of the M possible measurements are captured, with M′ ≪ M.

11. **The consequence: context must be estimated, not measured.**  
	Because you can't read the situation directly, you infer it from indirect signals. If the accelerometer shows rhythmic motion and the heart rate is raised, the person is _probably_ running. Formally, the system estimates x = f(z), or P(x | z): the probability of situation x given measurements z. It's always a best guess with some uncertainty, never a certainty.

12. The 5 context types

	Each type is something the system wants to know, estimated from certain sensor signals:
	
| Context type            | What it estimates                                                    | Signals it uses                                     |
| ----------------------- | -------------------------------------------------------------------- | --------------------------------------------------- |
| **User activity**       | What the person is doing: sitting, walking, eating, drinking         | Motion (accelerometer), interaction                 |
| **User state**          | What's happening inside the person: stress, physical effort, emotion | Heartbeat, respiration                              |
| **Environmental state** | What's around them: light level, noise, rain, window open            | Light and sound sensors                             |
| **Location**            | Where they are: office, lecture hall, elevator, home                 | GPS and navigation data, Wi-Fi or Bluetooth beacons |
| **Digital activity**    | What they do online: posts, likes, app usage                         | Social media, websites visited, phone usage         |

The distinction people most often mix up is **user activity versus user state**. Activity is what you do on the outside (walking). State is what's going on inside you (stressed). In a matching question, "heart rate shows stress" is user state and "accelerometer shows walking" is user activity.

13. "Estimation of current situation with background data"

	The current sensor readings aren't the only input. The system also uses **background data**: what it already knows about the person. That includes their normal routine, their typical resting heart rate, their medical history, the time of day, and their usual sleep schedule.
	
	Example: a heart rate of 90 bpm at 3 a.m. means little until you compare it with background data. If this person's usual night-time rate is 55, that's a big deviation. If they work night shifts and are usually active at that hour, it's normal.
	
	That's the point of the COVID data-donation example in the slides. They had to normalise against each person's **individual baseline**, because a resting heart rate that's high for one person is normal for another.
	
	Once the system has worked out the context, what does it do with it? There are two options. The difference is **who acts on the context: the application itself, or the user.**

 14. Active: the app acts on it

The application **changes its own behaviour automatically**, without asking the user.

Examples:

- Your phone detects that you're driving and switches to "Do Not Disturb".
- A smartwatch detects that you've started running and begins logging a workout on its own.
- A fall detector senses a fall and automatically calls emergency services.
- An insulin pump sees glucose rising and adjusts the insulin dose. (That's a closed loop.)

 15. Passive: the app shows it or saves it, and the user decides

The application **doesn't change its behaviour**. It just makes the context available, in one of two ways:

1. **It presents the context now** to an interested user. Example: the watch shows "Your stress level is high" or "You've been sitting for 2 hours", and you decide whether to do anything.
2. **It stores the context so the user can look it up later** ("persistent"). Example: a sleep tracker saves last night's sleep phases, and you check them in the morning. Or an activity log a doctor reviews at the next visit.

The slide uses a fitness tracker (Fitbit) as the example. A fitness tracker is mostly passive: it records and displays your steps, sleep and heart rate, and you decide what to do with them.


16. The context processing chain
![[Pasted image 20261206223014.png]]

This is the pipeline that turns raw sensor signals into context: an estimate of what the person is doing or how they are. Read it left to right. I'll use a smartwatch working out whether someone is exercising as the running example.

**1. Signal acquisition.** Collect raw data from several context sources at once: the accelerometer, the heart-rate sensor, GPS. Each source gets its own row in the diagram.

**2. Signal/data preprocessing.** Clean each signal separately:

- **Amplify:** strengthen weak signals.
- **Filter:** remove noise, for example arm jitter or electrical interference.
- **Outlier removal:** throw away impossible values, like a heart rate of 300 when the strap slipped.

This step exists because of the second key problem you just learned: measurements are noisy.

**3. Feature extraction.** Turn each cleaned signal into a few useful numbers. A raw signal has thousands of values per minute, and a model needs a summary.

- **Time features:** mean, standard deviation, maximum, number of peaks. Example: average heart rate per minute, or steps per minute.
- **Spectral (frequency) features:** the dominant frequency. Example: walking produces a regular rhythm of about 2 steps per second in the accelerometer, and running a faster one.

**4. Pattern recognition.** This is where the separate rows **merge**. Features from all sources are combined (sensor fusion), and a model produces an output. There are four kinds of task:

- **Classification:** pick a category. "Walking, running or sitting?"
- **Regression:** estimate a continuous value. "Stress level 0–100" or "calories burned".
- **Discovery:** find unknown patterns without labels (clustering). "This person has a recurring evening activity pattern."
- **Spotting:** find short, specific events inside a long continuous stream. "A drinking gesture at 14:32" or "a fall happened here". The difficulty is that the event is rare and the rest of the stream is irrelevant.

**5. Knowledge inference.** Put the recognised patterns into higher-level meaning:

- **Hierarchy representation:** build up the levels from the temporal hierarchy you saw earlier. Atomic activities (walking, standing) → activities (commuting) → daily routine (going to work).
- **State tracking:** follow the context over time instead of judging each moment alone. If the person was running a second ago, they are probably still running now. HMMs, which come up in Ch-5, do exactly this.

**Two things to remember for the exam:**

- Steps 1–3 happen **separately for each source**, and the sources are **fused at step 4**.
- Know the order and the example operations at each step. A matching question like "filter, outlier removal → which step?" (preprocessing) or "spotting → which step?" (pattern recognition) is very possible.

17. Digital health app challenges

These are the four problems that make it hard to bring health apps into real medical use:

**1. Evaluating data privacy.** Health data is very sensitive, yet many apps leak it. The slides cite a study where 19 of 24 medical apps shared data with 55 other parties. Someone has to check whether an app really protects data, and that's difficult to verify.

**2. Documenting positive care effects, continuously.** An app has to prove it actually helps patients: fewer symptoms, better outcomes. "Continuously" matters because apps are updated all the time, so a study done once on version 1.0 may not hold for version 3.0. Evidence has to keep being collected.

**3. Official rating of digital health apps.** With hundreds of thousands of health apps, how does a doctor or patient know which are trustworthy? An official system is needed to assess and rate them. In Germany, that's the DiGA directory run by the BfArM.

**4. App store and national revenue handling.** Apps are sold through Apple and Google's global stores, but healthcare is paid for nationally, through health insurance. That raises practical questions: how does a German insurer reimburse an app bought from a US app store, and how do prescriptions work?

**How these link to DiGA (quiz questions 6–8):** the DiGA system is Germany's answer to these challenges.

- Privacy: an approved app must meet data-protection requirements.
- Evidence: it must show a positive care effect.
- Rating: it appears in an official registry.
- Payment: doctors can prescribe it and health insurance reimburses it.

Ongoing evaluation, combining self-certification with continuous monitoring, addresses the "continuously" part of challenge 2.

Don't confuse these four app challenges with the **three DTx challenges** from slide 66 (evidence, privacy, adoption). They overlap but are separate lists, and a question could use either.



## Links:

202610191204
