# User-Forecasting-Adjustment-Warning-System
An initial study to understand human interventions to automatic container demand forecasts using XAI turned into a prediction model to identify harmful adjustments before implementation. The conceptual warning system and estimated cost reduction calculation are shown in the attached files. In collaboration with Hapag-Lloyd AG.


## Project Description

**Context:**<br>
Operational demand forecasts for empty container repositioning (ECR) are frequently subject to manual adjustments by human decision-makers. While these adjustments can incorporate additional domain knowledge, they can also negatively affect forecasting accuracy.

**Objective:**<br>
Develop a warning system that identifies potentially harmful manual forecast adjustments before their implementation, supporting human decision-making and improving forecast reliability.

**Methodological approach:**<br>
Development and evaluation of machine learning-based classification models to distinguish beneficial from harmful forecast adjustments using nested temporal cross-validation and GBDTs.

**Risk-oriented optimization:**<br>
Prioritization of high classification precision to minimize unnecessary warnings and maintain user confidence in the system.

**Decision support:**<br>
Integration of predictive analytics into the human forecast adjustment process, enabling users to reconsider potentially harmful adjustments before implementation while retaining decision-making authority.

**Warning reliability:**<br>
Identification of **30% of harmful forecast adjustments with a precision of 90%** before their implementation, demonstrating the potential of machine learning-based warning systems to improve human-in-the-loop forecasting.

**Economic impact:**<br>
Using cost estimations from business experts, an estimated **3.8 million US dollars annually** could be saved by preventing harmful forecast adjustments, tested on 2024 data.

**Scientific dissemination:**<br>
Research findings presented at the 2026 IEEE International Conference on Intelligent Transportation Systems (ITSC). A pre-print can be found here: https://doi.org/10.15480/882.20304



**Data description**<br>
Training Data: 2021-2023, six different global regions, ~200 transport relations
Validation Data: last 30 weeks of 2023
Test Data: 2024

**Data availability and confidentiality**<br>
This project was developed in an industrial context using proprietary operational data provided by Hapag-Lloyd AG. Due to confidentiality requirements, the original datasets, data-derived visualizations and experimental results can not be shared publicly.
