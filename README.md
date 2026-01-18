# CFS25 BSPD Introduction

## Rules FSG26

> T11.6 Brake System Plausibility Device [EV only]

> T11.6.1 A standalone non-programmable circuit, the BSPD, must open the SDC, see EV6.1 when hard braking occurs when ≥5kW power is delivered to the motors.  The SDC must remain open until power cycling the LVMS or the BSPD may reset itself if the opening condition is no longer present for more than 10s.

> T11.6.2 The action of opening the SDC must occur if the implausibility is persistent for more than 500ms.

> T11.6.3 The BSPD must be directly supplied, see T1.3.1, from the LVMS, see T11.3.

> T11.6.4 Standalone is defined as there is no additional functionality implemented on all required PCBs. The interfaces must be reduced to the minimum necessary signals, i.e. power supply, required sensors and the SDC. Supply and sensor signals must not be routed through any other devices before entering the BSPD.

> T11.6.5 To detect hard braking, a brake system pressure sensor must be used. The threshold must be chosen such that there are no locked wheels and the brake pressure is ≤30 bar.

> T11.6.6 To measure power delivery, a DC circuit current sensor only must be used. The threshold must be chosen to an equivalent of ≤5kW for maximum TS voltage.

> T11.6.7 It must be possible to separately disconnect each sensor signal wire for technical inspection.

> T11.6.8 All necessary signals are System Critical Signal (SCS), see T11.9.

> T11.6.9 The BSPD including all required sensors must not be installed inside the TSAC.

> IN 4 Electrical Inspection

> IN 4.1.3 The BSPD will be tested by sending an appropriate signal that represents the current, to achieve ≤5kW whilst pressing the brake pedal. This test must prove the functionality of the complete BSPD except for any commercially available current sensors. ends of a current transducer’s auxiliary winding must be insulated.

> IN 4.2.1 Tools needed for the BSPD Check must be presented at electrical inspection.

## Design Consideration:

**The threshold for the Current Sensor Signal should be set to 5kw in the worst case. **

#### 1. HASS 100-s:

*Check [HASS_100-S.pdf](HASS_100-S.pdf) for formulas and data.*

The analog output voltage:
$$
U_{out} = U_{OE} \pm 0.625 \cdot \frac{I_P}{I_{PN}}
$$
Where $U_{OE}$ is the Electrical offset voltage, $I_P$ is measured current, $I_{PN}$ is Primary nominal RMS current which equals 100A.

#### 1.1 $U_{OE}$

For CFS26, a differential amplifier is used to minimize the influence of tolerance on threshold. So when take the difference between current sensor output and reference voltage, the tolerance of reference voltage($U_{ref}$)  can be ignored.

But temperature tolerance of Electrical offset voltage($U_{OE}$) should be considered. 

Designed operating temperature is 25$^\circ C$. Assuming the ambient temperature is 35$^\circ C$ (designing for FSG), then we can have $\Delta T = 35 - 25 = 10^\circ C$ .


$$
\Delta U_{OE.temp.max}=TCU_{OE.max} \cdot ΔT = 0.1 mV/K \cdot 10K = 1mV
$$
Then we can have $U_{OE}$:
$$
U_{OE.min}=2.5V-0.015V-1mV=2.484V
$$

#### 1.2 $I_P$

For CFS26, the TS max voltage is 600V.

$T_S.max = 600V$

Current at 5kW:
$$
I_P = \frac{5000W}{600V} \approx 8.333A
$$
#### 1.3 $U_{out}$:

Minimum voltage that comes out of current sensor at 5kw is:
$$
U_{out.min}=U_{OE.min}+0.625\cdot\frac{I_P}{I_{PM}}=2.484+0.625\cdot\frac{8.333}{100}\approx2.536V
$$

### 2. BSPD

In BSPD, there are 4% of tolerance in its 5V regulator. So for the reference voltage in differential amplifier:
$$
U_{ref.DA}=2.5\times\left(1\pm0.04\right)V
$$

$$
U_{ref.DA.min}\ =\ 2.4V
$$

Then the amplified voltage of current sensor output at $5kW$ should be:
$$
U_{CS.Amplified}=\left(U_{out.th}-U_{ref.CS}\right)\times20+U_{ref.DA}=3.12V
$$
Best design for this threshold should be a voltage divider of $22k\Omega$ and $39k \Omega$

The threshold will be $3.119V$ assuming a 1% tolerance in both resistors.

If we derive back than in the ideal case with no component errors, the BSPD is triggered at a power level of 2856 W.





## Conclusions

Thresholds are set as below：

​	Current Sensor Threshold = $3.12V$
​	Hard Braking Threshold = 1.4285 V = $23.21 Bar$
​	Sensor Short to GND Threshold (SCS Check) = $0.2941 V$
​	Sensor Short to Supply Threshold (SCS Check) = $4.7058 V$
​	Implausibility check delay = $470 ms$
​	Self-reset time delay = $11.37 s$



 





