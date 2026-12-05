# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

---
| **Name:** | Aravind Kumar.P | **Reg. No.:** |26018890 |

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="1549" height="749" alt="WhatsApp Image 2026-12-05 at 8 18 07 PM" src="https://github.com/user-attachments/assets/751a04c0-817c-4d93-95a3-463cd9ed606e" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="1599" height="579" alt="WhatsApp Image 2026-12-05 at 8 18 21 PM" src="https://github.com/user-attachments/assets/5e9a9b71-6e28-49ea-b05f-99a668345e62" />

**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1600" height="663" alt="WhatsApp Image 2026-12-05 at 8 56 29 PM" src="https://github.com/user-attachments/assets/3a6ebbd3-f188-45de-bbb3-82693eabdcc9" />


**Figure 3:** Full wave bridge rectifier without filter


### Full wave bridge rectifier with filter

<img width="1600" height="539" alt="WhatsApp Image 2026-12-05 at 8 56 48 PM" src="https://github.com/user-attachments/assets/a756f9af-3f00-4e7a-94cd-43e14240e32a" />

**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="907" height="675" alt="image" src="https://github.com/user-attachments/assets/3ceb1606-bacb-44bf-b8ca-0df03836114c" />
<img width="1042" height="657" alt="image" src="https://github.com/user-attachments/assets/5317d176-40e1-4ada-89fe-d6c362032f13" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="857" height="687" alt="image" src="https://github.com/user-attachments/assets/b48788f8-460e-49b7-acb0-972e91e2a9e8" />
<img width="1037" height="648" alt="image" src="https://github.com/user-attachments/assets/8fa63499-d3bb-4517-8246-a12db8b00635" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform


<img width="860" height="677" alt="image" src="https://github.com/user-attachments/assets/51dcb8a9-8863-4006-9136-0f7dfbb511cb" />
<img width="1050" height="642" alt="image" src="https://github.com/user-attachments/assets/e1091ea5-cd81-4e16-ab86-8ccb4735f249" />

**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform
<img width="917" height="685" alt="image" src="https://github.com/user-attachments/assets/94cc846e-8666-4588-bd6b-31ddd1b135c5" />
<img width="1042" height="652" alt="image" src="https://github.com/user-attachments/assets/a005bcf2-d4aa-4428-8141-e7c578677e21" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

 ### Tabulation:
## Half wave rectifier:
 <img width="1600" height="371" alt="WhatsApp Image 2026-12-05 at 7 55 30 PM" src="https://github.com/user-attachments/assets/e0f64667-f2e3-40e0-86bd-42e5c1f37d7f" />

## Full wave rectifier:
<img width="1452" height="461" alt="WhatsApp Image 2026-12-05 at 8 46 50 PM" src="https://github.com/user-attachments/assets/4d1bc875-ef96-4c30-97a2-0308d9747be8" />




### MODEL graph:
## Half wave rectifier:

 <img width="1600" height="551" alt="WhatsApp Image 2026-12-05 at 7 55 30 PM (1)" src="https://github.com/user-attachments/assets/1a907ff2-209c-4f00-a6c7-536760315226" />

 ## Full wave rectifier:
 <img width="1428" height="646" alt="WhatsApp Image 2026-12-05 at 7 55 31 PM" src="https://github.com/user-attachments/assets/63296f5e-6e77-4ea3-86c8-cffa4e213cdc" />



## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
