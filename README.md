# Sound-Localizing Cat-Ear Headband

An embedded hardware project that uses a **3-channel electret microphone array** and a custom **analog pre-amplifier PCB** to detect the direction of incoming sound and actuate motorized cat ears toward the source.

## Overview

To localize sound reliably on a 3.3V microcontroller without clipping or losing quiet audio cues, each microphone channel requires a dedicated analog front-end (AFE) that biases, filters, and amplifies microvolt-to-millivolt electret signals into a clean, full-range ADC input.

### Key Features
* **2-Channel Microphone Array:** Captures relative amplitude and timing differences across three spatial positions for directional sound localization.
* **Custom Analog Front-End:** Single-supply (3.3V) inverting op-amp pre-amplifiers built around the `MCP6002`, biased at $1.65\text{ V}$ mid-rail.
* **Full Audio Bandwidth:** Engineered to preserve frequencies up to $20\text{ kHz}$ (capturing high-pitched cues like jingling keys) while rejecting DC offset and out-of-band noise.
* **Hierarchical Schematic Design:** Modular Altium Designer project separating power management (`power.SchDoc`) and analog signal conditioning (`signal.SchDoc`).

---

## System Architecture

```text
[ 2x Electret Mics ] ──▶ [ 2-Ch Inverting Pre-Amp (MCP6002) ] ──▶ [ MCU 12-bit ADC ] ──▶ [ Localization Algorithm ] ──▶ [ Ear Actuators ]
                                        ▲
                                        │
                        [ Power Regulation (5V / 3.3V) ]
```

---

## Analog Front-End (AFE) Design

Each of the three channels uses an **inverting op-amp topology** with a `MCP6002` (1 MHz Gain-Bandwidth Product) operating on a single $3.3\text{ V}$ supply.

### Design Constraints & Trade-Offs
1. **Microphone Source Impedance:** Electret capsules (e.g., `CMC-6027`) behave as a voltage source in series with $\approx 2.2\text{ k}\Omega$ output impedance. Input resistance ($R_3$) must be sized appropriately to avoid excessive signal loading.
2. **Gain Window ($37\times$–$45\times$):**
   * **Noise Floor:** Normal conversation produces $\sim 0.5$–$1\text{ mV}_{pp}$ at the mic. On a $3.3\text{ V}$ 12-bit ADC ($1\text{ LSB} \approx 0.8\text{ mV}$), sufficient gain is needed to lift quiet sounds cleanly above quantization noise.
   * **Headroom:** Excessive gain causes loud sounds (e.g., claps) to rail all three channels simultaneously, breaking amplitude-based direction finding.
   * **Bandwidth Ceiling:** With a $1\text{ MHz}$ GBW and a $20\text{ kHz}$ target bandwidth, single-stage gain is physically capped at:
     $$\text{Max Gain} = \frac{1\text{ MHz}}{20\text{ kHz}} = 50\times$$
3. **Eliminating Redundant Input Biasing ($R_1$):** Because the inverting terminal sits at AC virtual ground ($1.65\text{ V}$ DC), $C_1$ and $R_3$ naturally form the input high-pass filter. Omitting a separate resistor to ground avoids loading the mic further, prevents shifting the high-pass cutoff, and stops DC leakage current from pulling the $1.65\text{ V}$ mid-rail bias toward the $3.3\text{ V}$ rail.

### Component Values (Per Channel)

| Component | Value | Function |
| :--- | :--- | :--- |
| **Op-Amp** | `MCP6002` | Dual rail-to-rail I/O op-amp ($1\text{ MHz}$ GBW, $3.3\text{ V}$ single-supply) |
| **$C_1$** | $1\ \mu\text{F}$ | AC coupling / DC-blocking capacitor; forms high-pass filter with $R_3$ |
| **$R_3$** | $2.2\text{ k}\Omega$ | Input resistor setting input impedance and high-pass cutoff |
| **$R_2$** | $82\text{ k}\Omega$ | Feedback resistor setting op-amp gain ($\approx 37.3\times$) |
| **$C_2$** | $100\text{ pF}$ | Feedback capacitor setting low-pass roll-off to maintain $20\text{ kHz}$ bandwidth |

---

## Hardware & Schematic Structure

Designed in **Altium Designer** using a hierarchical multi-sheet layout:
* `top.SchDoc` — Top-level sheet linking power and signal blocks via synchronized ports and sheet entries.
* `power.SchDoc` — $5\text{ V}$ step-up and $3.3\text{ V}$ regulation rails for actuators, logic, and analog circuitry.
* `signal.SchDoc` — 3-channel microphone bias, AC-coupled pre-amplifier stages, and mid-rail ($1.65\text{ V}$) virtual ground generation.

---

## Project Status & Roadmap

- [x] Analog front-end topology selection and first-principles gain/bandwidth calculations
- [x] Hierarchical schematic capture in Altium Designer (`power.SchDoc`, `signal.SchDoc`)
- [ ] ERC validation and PCB layout (separating analog mic paths from switching power/servo noise)
- [ ] Board fabrication, bring-up, and Bode plot / bench verification
- [ ] Embedded firmware for 3-channel ADC sampling, direction-of-arrival estimation, and servo control

---

## Tools Used
* **EDA:** Altium Designer
* **Analysis & Bench Testing:** Oscilloscope / Frequency-response verification
* **Firmware:** C / Embedded MCU (TBD)
