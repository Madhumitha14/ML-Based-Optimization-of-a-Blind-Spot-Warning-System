### Overview

This project investigated the potential of **machine learning–based approaches** to enhance braking event classification and overall system adaptability of an  advanced driver assistance system (ADAS).  
Motivated by the limitations of traditional rule-based decision logic, particularly high false-positive rates and complex parameter tuning. The study explored **data-driven solutions** to improve decision accuracy and reduce unnecessary braking interventions.

The goal is to **improve braking intervention performance** through a **supervised binary classification approach**.  
Seven machine learning models are used to classify **breaking intervention events** into two categories:

- **Critical events:** hazardous situations where braking is required  
- **Non-critical events:** false-positive activations where braking is not necessary  

The classification relies on **multi-sensor input data** collected from the vehicle’s environmental perception system. 
By leveraging **real-world** and **simulation-based** datasets, the models capture complex sensor interactions and nonlinear dependencies, minimizing the need for manually defined thresholds.

Ultimately, this framework aims to:

- Enhance ADAS decision-making accuracy  
- Reduce false-positive braking interventions  
- Improve driver trust and comfort  
- Provide a **scalable, adaptable foundation** for safety-critical automation

### Confidentiality Note

This repository contains **genericized and anonymized code** derived from a larger research project.  
All proprietary signal names, internal identifiers, and dataset references have been **removed or replaced with placeholders** to protect confidential information.  
Users may substitute their own data with a similar structure to reproduce and extend the framework.
