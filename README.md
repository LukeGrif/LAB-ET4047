# Week 09 Lab — Understanding the Timer & Proximity Check Logic (ET4047)

**Module:** ET4047 · **Author:** Luke Griffin
**University of Limerick — Department of Electronic & Computer Engineering**

This lab compares a LabVIEW timer sub-VI with an equivalent Arduino function.
The timer adds the time between calls (Δt) to an elapsed time only while the
switch is active, and reports three states: **Running**, **Paused** and **Done**.

| File | What it is |
|------|------------|
| [`W09 LAB Understanding the Timer and Proximity Check Logic.docx`](W09%20LAB%20Understanding%20the%20Timer%20and%20Proximity%20Check%20Logic.docx) | Lab document: LabVIEW vs Arduino comparison, with the matching `Timer.ino` code beside each step |
| [`Timer/Timer.ino`](Timer/Timer.ino) | Arduino sketch: switch between D2 and GND (`INPUT_PULLUP`), 10 s target, status printed to the Serial Monitor at 9600 baud |
