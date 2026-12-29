# Sharif University of Technology - Electrical Energy Systems Analysis I ⚡

**Term 14042 (Spring 2026)** · Department of Electrical Engineering · Amirali Fazeli

[Project report (Persian)](Project_Report.pdf) · [Assignment (Persian)](Project_Description.pdf) · [PowerWorld files](powerworld/)

## 🎯 Project Overview

Can a six-bus power system withstand a single transmission line outage without overloading other lines or violating bus voltage limits? I modeled the network in PowerWorld Simulator and used MATPOWER to evaluate operating points and reactive power compensation.

## 🛠️ Model & Analysis

* **Network:** Six 230 kV buses, three generators, and eleven transmission lines.
* **N−1 contingency analysis:** Disconnect one line at a time and check branch loading and bus voltages.
* **AC optimal power flow:** Use MATPOWER's MIPS solver to adjust generator dispatch and voltage setpoints.
* **Corrective measures:** Compare shunt capacitor placement and tighter line limits, then check the resulting operating points in PowerWorld.

## 📂 Repository Structure

| File | Contents |
| --- | --- |
| [Project_Description.pdf](Project_Description.pdf) | Network data and assignment requirements |
| [Project_Report.pdf](Project_Report.pdf) | Power flow results, contingency tables, and MATLAB/MATPOWER code |
| [powerworld/newcase.pwb](powerworld/newcase.pwb) | PowerWorld network case |
| [powerworld/newcase.pwd](powerworld/newcase.pwd) | Matching one-line diagram |

## ▶️ Opening the Model

Download both PowerWorld files into the same folder. Open **newcase.pwb** in PowerWorld Simulator and load **newcase.pwd** if the diagram does not open automatically. Use **Tools → Contingency Analysis** to review line outages. The MATLAB code for the optimization study is included in the report.
