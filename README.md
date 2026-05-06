# HealthSync: The intelligent Triage Overlay
An offline-first mathematical engine for low-resource clinical environments.

##📋 *Project Overview*

HealthSync is a non-invasive, "read-only" middle layer system designed to be layered on legacy Hospital Information Management Systems (HIMS). It transforms static patient data into a dynamic, real-time priority dashboard using a Weighted Deviation Model.
The system is specifically engineered for "infrastructure-sparse" environments, addressing critical failure points like network instability and power outages ("Lights Out") common in Ghanaian polyclinics.

##🛠️ **Core Engineering Principles**

1. The Mathematical Pivot: Weighted Sum Logic
BY moving away from standard Cosine Similarity (which measures the "angle" of illness) to a magnitude-aware model.
$$Priority Score = [(\text{Vital Points}) + (\text{Vulnerability Points})] \times (\text{Multiplier})$$

2. Binary-Over-JSON Transmission
To combat low-bandwidth conditions (2G/EDGE), HealthSync utilizes binary formats like Protocol Buffers or MessagePack.  
-Efficiency: Reduces data packet size by up to 80%.  
-Reliability: Ensures the system remains functional even when the network    is crawling.

3. "Zero-Network" Fail-safe: QR Code Sync
If the central network fails, the system generates a QR code containing the binary-encoded triage data. A doctor can scan this code to instantly receive the patient's intelligence without needing a server.

4. Non-Invasive "Read-Only" Architecture
The system "listens" to the data input stream of official databases (like LHIMS/DHIMS) without writing to them.  
-Security: Reduces legal liability and data integrity risks.  
-Historical AI: Pulls past patient records to "bump" priority if vitals show a declining trend over multiple visits.

##🔬 *Clinical Parameters & Multipliers*

### **Objective Vital Core**
Heart Rate (Pulse): Measures circulatory stress.
Systolic BP: Essential for identifying shock. 
Respiratory Rate: The most sensitive indicator of a "crashing" patient.  Oxygen Saturation (SpO2): Critical for respiratory distress. 
Temperature: Vital for identifying sepsis or malaria.  

*Subjective "Red Flag" Multipliers*
Certain diagnostic factors act as instant multipliers ($2.0\times$ to $3.0\times$), pushing patients immediately to the Red Zone:  
-Airway Obstruction
-Active Convulsions
-Severe Trauma
-Uncontrolled Bleeding

*Vulnerability & Resource Buffers*
-Age Factor: Infants ($<1$) and Elderly ($>65$) receive a mathematical "bump".
-Wait-Time Decay: To prevent neglect, $0.5$ points are added to the score for every 30 minutes spent in the queue. 

## 📂 *Repository Structure*
