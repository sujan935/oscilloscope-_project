<img width="720" height="496" alt="image" src="https://github.com/user-attachments/assets/59ddc6ef-44b4-4630-a02e-9b7bfa911548" /># **OSCILLOSCOPE PROJECT REPORT** 
### **One-line idea:**

An oscilloscope captures a voltage signal over time and displays it as a waveform on a screen.
### **Working Principle of DSO:**
A Digital Storage Oscilloscope (DSO) works by first taking an analog input signal and scaling it to a safe level.
- The signal is then sampled at regular intervals using a time-controlled system.
- An ADC converts these sampled voltages into digital values.
- These digital samples are stored in memory for processing and analysis.
- Finally, the stored data is displayed as a waveform on the screen, with triggering used to stabilize the display.
  
  ### **Block Diagram of Oscilloscope(Normal DSO which we use in our college)**
  ![image alt](https://github.com/sujan935/sujan_level-1--images/blob/main/Screenshot%202026-06-27%20211805.png?raw=true)

  ### **Explanation Of Each Block**
1. **Amplifier (Vertical Amplifier) :**
The amplifier block receives the raw analog input signal and adjusts its voltage amplitude to an optimal operating level. It scales weak signals upward or attenuates overly strong signals to prevent distortion in the later stages of the system. The user interacts with this block directly through the volts-per-division knob to adjust the vertical scale. It ensures the signal stays perfectly within the dynamic range of the digital hardware for maximum accuracy. After conditioning the signal, it splits the output to feed both the main digitizer path and the trigger circuitry.

2. **Digitiser (Analog-to-Digital Converter):**
The digitizer acts as an Analog-to-Digital Converter (ADC) that samples the continuous analog signal from the amplifier. It converts these continuous voltage levels into a discrete sequence of binary digital values that a computer can read. The sampling rate of this block determines how accurately fast-changing real-world signals can be captured without losing data. It serves as the primary bridge connecting the physical analog domain to the digital processing and memory units. The bit resolution of this specific component defines the overall quantization accuracy along the vertical measurement axis.

3. **Memory :**
The memory block acts as a digital storage vault that holds the stream of binary data points produced by the digitizer. It retains thousands or millions of sequential data samples so they can be processed and viewed even after the signal ends. This digital retention allows the oscilloscope to capture and display pre-trigger information that occurred before a specific event. The storage capacity of this block directly dictates the maximum record length and time duration of a single waveform capture. Because data is saved digitally, the captured waveform can be stored indefinitely on the display screen without fading away.

4. **Analyser Circuitry :**
The analyser circuitry retrieves the raw binary data points that have been temporarily stored inside the system memory. It acts as the computational brain of the digital storage oscilloscope by processing and filtering the raw digital data. This block automatically calculates critical waveform parameters such as peak-to-peak voltage, signal frequency, and rise time variations. It can manipulate data mathematically to perform advanced analytical functions like Fast Fourier Transforms for frequency domain viewing. Finally, it formats and structures the processed data stream to prepare it for the upcoming visual reconstruction phase.

5. **Waveform Constructio:**
The waveform construction block takes the discrete, processed digital data samples and reconstructs them into a cohesive visual curve. It utilizes advanced interpolation techniques like linear or $sin(x)/x$ algorithms to fill in the empty spaces between captured points. This mathematical processing ensures a smooth, continuous line is visible to the user rather than a collection of isolated dots. It maps the finished coordinate points precisely onto the display grid system to recreate the original analog shape. The finalized graphical data is then sent directly to drive the vertical deflection system of the display architecture.

6. **Trigger**
The trigger block monitors the amplified input signal to look for a specific, user-defined condition or voltage threshold. It detects precisely when the signal crosses a selected voltage level in either a positive-going or negative-going direction. Once this exact condition is met, the trigger circuit fires a synchronization pulse directly to the time base system. This synchronization ensures that repeated signal sweeps always begin at the exact same physical point on the display grid. Without the trigger block stabilizing the capture sequence, the displayed waveform would drift chaotically and unreadably across the screen.

7. **Clock :**
The clock block generates a highly precise, stable periodic train of timing pulses that regulates the entire system. It serves as the master electronic heartbeat that synchronizes the timing and operation of all the digital components. It directly controls the exact intervals at which the digitizer takes physical samples of the incoming analog signal. The absolute stability of this internal timing unit prevents measurement errors such as sampling jitter from distorting data. It feeds its stable timing pulses directly into the time base block to maintain strict temporal accuracy across measurements.

8. **Time Base :**
The time base block controls the horizontal sweep speed and temporal scaling across the grid display of the system. It translates the raw timing pulses received from the clock into structured horizontal positioning commands for the display. It responds immediately to pulses from the trigger block to initiate the horizontal timeline sweep at the correct moment. This block corresponds directly to the seconds-per-division scale selected by the user on the instrument's front control panel. It guarantees that the horizontal axis of the displayed waveform accurately matches the true physical duration of the signal.

9. **Horizontal Amplifier :**
The horizontal amplifier takes the sweep or positioning signals coming out of the time base generation block. It amplifies the voltage of this time-dependent signal to the higher levels required to drive the physical display plates. This block directly controls the horizontal deflection subsystem to dictate the left-to-right position of the drawing tool. It ensures that the electron beam sweeps smoothly and accurately from left to right across the screen grid. The high-voltage output of this amplifier is connected directly to the horizontal deflection plates of the display device.

10. **CRT (Cathode Ray Tube) :**
The CRT block acts as the final visualization screen where the reconstructed input waveform is physically drawn. It contains internal vertical and horizontal deflection plates that use electric fields to manipulate an internal electron beam. The vertical plates move the electron beam up and down based on the processed voltage amplitudes of the input signal. Simultaneously, the horizontal plates sweep the beam from left to right to represent the progression of time. When the energized electron beam strikes the phosphor-coated screen, it glows to create the visible trace seen by the user.
  
**Note:** Our oscilloscope also resemble the same working principe but some blocks are added and removed from the normal one !!!.

### **Next Coming to Our Oscilloscope Block Diagram**
![image alt](https://github.com/sujan935/sujan_level-1--images/blob/main/block%20daigram.jpg?raw=true)

1. **220V AC Input :**
This stage acts as the primary electrical source that draws high-voltage alternating current directly from the main power grid. It delivers the raw energy needed to power the entire system, requiring careful regulation before it can safely interface with any sensitive electronic components downstream.

2. **Fuse + MOV + NTC :**
This safety block acts as the front-line defense mechanism protecting the system from dangerous electrical faults and power surges. The fuse prevents overcurrent, the Metal Oxide Varistor (MOV) clamps high-voltage spikes, and the Negative Temperature Coefficient (NTC) thermistor limits safe inrush currents.

3. **SMPS :**
The Switched-Mode Power Supply (SMPS) efficiently converts the high-voltage AC input into a stabilized, lower-voltage DC output. It utilizes high-frequency switching to regulate power while maintaining a compact footprint and generating minimal waste heat during the conversion process.

4. **5V / 3.3V :**
This block represents the localized voltage regulation stage that steps down and stabilizes the DC power from the SMPS. It establishes the clean, fixed voltage rails required to power the digital microcontrollers, integrated circuits, and peripheral components across the circuit board.

5. **Input Protection :**
This stage safeguards the measurement signal path by suppressing transient voltage spikes and clipping any signals that exceed safe operating thresholds. It ensures that accidental overvoltages on the test probes do not damage the sensitive processing and conversion circuitry down the line.

6. **Voltage Divider :**
The voltage divider uses a network of precise resistors to scale down high-amplitude input signals to a lower, safer voltage range. This attenuation ensures that the incoming waveform matches the exact input voltage constraints required by the analog-to-digital converter.

7. **AC/DC Coupling :**
This circuit allows the user to select whether the system blocks the DC offset or passes the entire signal forward. Selecting AC coupling filters out steady DC levels using a capacitor to isolate small AC variations, while DC coupling passes the absolute signal.

8. **Offset Circuit :**
The offset circuit shifts the incoming signal's voltage level upward or downward to fit cleanly within a positive reference window. This biasing is necessary to prevent negative voltage peaks from clipping when entering components that only accept positive inputs.

9. **ADC (MCP3008) :**
The MCP3008 is an Analog-to-Digital Converter that samples the conditioned analog voltage waveforms at high speeds. It translates these continuous real-world voltage levels into discrete 10-bit digital data streams that can be communicated over a serial interface.

10. **ESP32-S3 MCU :**
The ESP32-S3 microcontroller serves as the main computational brain that handles data processing, timing controls, and peripheral communications. It reads the digital sample streams from the ADC via SPI, processes the math, and manages the user interface routines.

11. **TFT Display :**
The Thin-Film Transistor (TFT) display serves as the final graphical user interface where the processed waveform data is visually drawn. It receives coordinate commands from the MCU to render real-time waveforms, measurement values, and menu options in full color.

### **Scope of Our Oscilloscope :**

Since we are using this as our slogan "Precision over proximity."
**Amplitude Range :** +- 5V (10V peak to peak)

**Frequency  Range :**
0Hz - 20kHz.

### **Design Part of Our Oscilloscope :**

There will be two main sections in our Oscilloscope.

  - Power Section
  - Input Signal Section

#### **Power Section :**

Since we are using 230V raw AC power , we have to take care anout our complete device protection . So first thing we have to reduce the 230V AC supply to useable DC i.e, for 5V constant DC supply.

  To achieve this we have to use SMPS (Switch Mode Power Supply). So for our Ocilloscope we are planning to put a SMPS of 230 --> 5V with rated current upto 2A. It will help to maintain constant 5V(which is necessery for all our components).

  ##### **Protection Circuit :**
This is overall protection for SMPS , and AC line and Microcontroller.

1) **FUSE :**
- The fuse is connected in series with the AC line and continuously carries current during normal operation.
 - If a fault occurs (like SMPS short circuit), current increases beyond its rating, causing the fuse wire to heat and melt, breaking the circuit.
- This protects the entire oscilloscope system by disconnecting power before any component damage or fire can occur.
  
2) **NTC THERMISTOR :**
  
- At power ON, the NTC thermistor has high resistance, which limits the inrush current caused by charging of SMPS input capacitors.
- As current flows, the thermistor heats up and its resistance drops to a very low value, allowing normal current flow during operation.
- This ensures a smooth startup and prevents stress or damage to the SMPS and downstream circuitry.
  
 3) **MOV (METAL OXIDE VARISTOR) :**
- The MOV is connected across the AC line and remains non-conductive during normal voltage conditions due to its high resistance.
- When a high voltage spike or surge occurs, its resistance suddenly drops and it conducts, diverting excess energy away from the circuit.
- This protects the SMPS and oscilloscope electronics from transient overvoltage conditions like lightning or switching surges.
  
  ### **Detailed Protection Circuit Connection :**

  ![image alt](https://github.com/sujan935/sujan_level-1--images/blob/main/protection.jpg?raw=true)
  
  ### **Input Signal Section :**
  So we set our range of +- 5V . But ESP32 S3 read only positive DC voltage . So we have to convert negative voltage to readable positve one . 

  So we are using offset , voltage divider and then protection circuit using Schokley diode (BAT54) to clip to 0- 3.3V. 

  Heart of our converting negative to readable positive is :

  #### **Vout = 0.33 * Vin + Offset(1.65 V)**

  #### **Verification using LTSPICE :**
  After 100s of trail and error method finally we both come up with circuit that is 99% works . 
  ![image alt](https://github.com/sujan935/sujan_level-1--images/blob/main/circuit.jpg?raw=true)

  #### **Output from LTSPICE :**
  This is for 10 peak to peak :
  ![image alt](https://github.com/sujan935/sujan_level-1--images/blob/main/Screenshot%202026-06-28%20163422.png?raw=true)
  
  This is for other value (more than 10V Peak to Peak)
  ![image alt](https://github.com/sujan935/sujan_level-1--images/blob/main/Screenshot%202026-06-28%20163449.png?raw=true)


Other design part will be continued in next meeting .

###           Thank You !!!!
  

