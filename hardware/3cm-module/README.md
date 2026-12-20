# 3 cm Tracking Generator Module (9.5–11.5 GHz)

The 3 cm module is the harmonic‑mode RF upconversion stage of the Tracking Generator.  
It reconstructs the analyzer’s 9.5–11.5 GHz sweep by combining:

- the analyzer’s 1st LO (LO_SA = 4.905–5.905 GHz)  
- the analyzer’s internal IF = 310.7 MHz (harmonic 2 mode)  
- a TG‑generated IF_TG = 310.7 MHz from an ADF4351  
- a doubled version of the analyzer’s 1st LO (LO₂ = 9.81–11.81 GHz) for the HMC220 mixer

All frequencies remain coherent with the analyzer because they are derived from the analyzer’s 1st LO and 10 MHz reference.


## Harmonic‑mode coherence

In the 3 cm band, the HP 8562A/B uses **2× harmonic mixing** with an internal IF of **310.7 MHz**.

The analyzer’s 1st LO follows:  
`2 × LO_SA = RF_SA + 310.7 MHz`  →  `LO_SA = (RF_SA + 310.7 MHz) / 2`

For RF_SA = 9.5–11.5 GHz, this yields:  
`LO_SA = 4.905–5.905 GHz`

This is the actual LO range the 3 cm TG module must track.


## Why the LO must be doubled

The HMC220 mixer requires:

- IF port: DC–4 GHz  
- LO/RF ports: 5–12 GHz  

The analyzer’s 1st LO (4.905–5.905 GHz) is too low for the HMC220 LO port.  
Therefore, the TG uses a ×2 multipiler (HMC204): `LO₂ = 2 × LO_SA = 9.81–11.81 GHz`, fitting the mixer’s LO range.


## IF_TG generation (ADF4351)

The TG generates a fixed IF signal using the ADF4351: `IF_TG = 310.7 MHz`.  
The MCU programs the ADF4351 via SPI and maintains sweep coherence with the analyzer’s 10 MHz reference.
A Band Pass Filter at 310 MHz follows the ADF4351 to maintain signal purity. 


## Mixer output and TG coherence

The HMC220 mixer produces: `RF_TG = LO₂ – IF_TG = RF_SA`  
Substituting the ranges:  
LO₂ = 9.81–11.81 GHz, IF_TG = 310.7 MHz → RF_TG = 9.5–11.5 GHz.  
This exactly matches the analyzer’s displayed frequency.


## Module architecture and building blocks

### HMC204 Analyzer LO doubler
- Input: LO_SA = 4.905–5.905 GHz  
- Output: LO₂ = 9.81–11.81 GHz  
- Purpose: shift analzer LO into HMC220 LO range while maintaining sweep coherence

### ADF4351 IF_TG generator
- Output: 310.7 MHz (fixed)  
- MCU‑controlled and reference‑locked  
- Purpose: provide the IF offset needed to reconstruct RF_TG

### Band-pass filter (310 MHz)
- Provide clean ADF4351 output  
- Ensures a clean IF signal reaches the HMC220

**HFSS modeling results optimized for standard LC values:** 

![310 MHz BPF](/hardware/3cm-module/images/bpf-310MHz.png)

### HMC220 mixer
- LO port: 9.81–11.81 GHz  
- IF port: 310.7 MHz  
- RF port: 9.5–11.5 GHz  
- Purpose: perform the upconversion that produces the 3 cm TG output

### RF gain stage
- RF Gain stage to provide ~0 dBn TG output 
- Maintains linearity across the sweep  
- Purpose: ensures appropriat elevel for HMC200 mixer

**10-12 GHz RF gain stage:** 

![10-12GHz Gain Block](/hardware/3cm-module/images/10-12GHz-Gain-Block.png)

### Band‑pass filter and output pad (9–12 GHz)
- Removes LO₂ leakage, IF_TG leakage, and mixer images  
- Ensures only the 9.5–11.5 GHz band reaches output SMA
- Pad ensures stable 50 Ω output at the TG output SMA connector

Did not succeed yet in modeling a proper BPF so, for now a simple lowpass filter on 0.8mm FR4. 

**HFSS modeling results for a stepped impedance lowpass filter:** 

![12 GHz LPF stepped impedance](/hardware/3cm-module/images/lpf-12GHz-SI.png)




## Performance targets

### Frequency performance
- Output band: 9.5–11.5 GHz  
- Must track analyzer sweep exactly  
- Fast settling to follow analyzer sweep speed

### Amplitude performance
- Target output: ~0 dBm  
- Flatness corrected at system level  
- No compression across sweep

### Spectral purity
- Low LO₂ leakage  
- Low IF_TG leakage  
- Spurs dominated by ADF4351 + multiplier chain  
- Phase noise dominated by analyzer LO

### Implementation constraints
- RF layout suitable for >10 GHz  
- Isolation between LO₂, IF_TG, and RF paths  

