# FLAP-0 BD3  
**Open FPGA CubeSat Development Board**

<br>

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/6c84066e-093c-4f0d-a342-967063078ad4" />
<br>

## Overview

FLAP-0 BD3 is an open-source FPGA-based CubeSat development board designed for education, research, and early-stage space systems prototyping. The board enables experimentation with reconfigurable logic, control systems, sensor interfacing, and hardware–software co-design using fully open design files and documentation.

BD3 serves as the foundational hardware platform in the FLAP-0 family.

## Intended Use

- CubeSat avionics learning and prototyping  
- FPGA-based reconfigurable logic experimentation  
- Control systems and payload interfacing  
- Hardware–software co-design education  
- Ground-in-the-loop and hardware-in-the-loop testing  

## Repository Contents

The [board layout](hardware/bd3_rev01/pcb) is provided as a BRD file. The [schematic](hardware/bd3_rev01/schematics) and [assembly drawings](hardware/bd3_rev01/assembly) are PDFs. The [bills of materials](hardware/bd3_rev01/bom) are Excel workbooks.

## Licensing

- Hardware license: [CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P-2.0)](LICENSE-HARDWARE)  
- Software license: [MIT](LICENSE-SOFTWARE)
- Documentation license: [CC-BY-SA-4.0](LICENSE-DOCUMENTATION)

## Open Source Hardware Certification

FLAP-0 BD3 is certified as **Open Source Hardware** by the Open Source Hardware Association (OSHWA)

- Project name. FLAP-0 BD3 – Open FPGA CubeSat Board  
- Hardware version. BD3 Rev 01  
- Certification UID. [US002794](https://certification.oshwa.org/us002794.html)  
- Website. https://www.flapkit.org 


## Disclaimer

FLAP-0 BD3 is a foundational FPGA CubeSat development board intended for education, research, and space systems prototyping, and it does not claim or provide space-qualified capabilities.

## Citation

If you use this board design, please cite it as below.

*Flapmax. FLAP-0 BD3: Open FPGA CubeSat Development Board*. GitHub. <https://github.com/flapkit/FLAP-0-BD3>

## Related works

| Year | Work | Venue and format |
| --- | --- | --- |
| 2026 | Dave Ojika (**Flapmax**), Nitesh Bakhati, Paolo D’Alessandro, Jonathan Gutmann, Antonio Marrero-Acosta, Srinidhi Magesh (**University of Florida**), Aidan Osuch, Joel Lee, Jin Kay Teo (**University of California Los Angeles**), Ben Cragin, Salvador Goya Perloiro, Lillian Kwon, Eric Lim, Maria Nolle, and Isabella Pier (**University of Southern California**). *FLAP-0: Lessons from Designing a KiboCUBE-Class Mission Using a Modular, AI-Native CubeSat Architecture*. | [IEEE SMC-IT/SCC — Research contribution SCC 43](https://smcit-scc.space/details/smc-it-scc-2026-papers/9/SCC-43-FLAP-0-Lessons-from-Designing-a-KiboCUBE-Class-Mission-Using-a-Modular-AI-N) |
| 2026 | Dave Ojika (**Flapmax**), Paolo D’Alessandro, Nitesh Bakhati, Antonio Marrero-Acosta, Jonathan Gutmann, Srinidhi Magesh (University of Florida), Ben Cragin (**University of Southern California**), and Joel Lee (**University of California Los Angeles**). *FLAP-0: Lessons from Designing a KiboCUBE-Class Mission Using a Modular, AI-Native CubeSat Architecture*. | [40th Annual Small Satellite Conference — Flash talk, SSC26-FT-68](https://smallsat.org/conference/flash-talks/) |
| 2026 | Nitesh Bakhati, Paolo D’Alessandro (**University of Florida**), Aidan Osuch (**University of California Los Angeles**), Ben Cragin, Isabella Pier (**Univesity of Southern California**), and Dave Ojika (**Flapmax**). *Mission Computing: Bounded Runtime Orchestration for Heterogeneous FPGA-Based Spacecraft Computing*. | [IEEE High Performance Extreme Computing Conference (HPEC) — Research contribution 332](https://ieeexplore.ieee.org/document/11802091) |
| 2026 | Maria Nolle and Salvador Goya Perloiro (**University of Southern California**). *Bounded Reconfiguration for Embedded Autonomy Using an AI-Native Control Stack*. | [embedded world North America — RISC-V Track, technical presentation](https://embedded-world-na.com/conference-program/#widget-ewna-schedule-2200660) |
| 2026 | Dave Ojika, Srinidhi Magesh (**Flapmax**), Leonidas Kosmidis, Iker Fernandez Andonegui, Marc Solé i Bonet, Eric Rufart Blasco (**Barcelona Supercomputing Center** and **Universitat Politècnica de Catalunya**), Projjal Gupta, Herman Lam (**NSF SHREC and University of Florida**), Aidan Osuch (**University of California Los Angeles**), Eric Lim, Isabella Pier, and Ben Cragin (**University of Southern California**). *Agentic Mission Computing for Autonomous Earth Observation*. | [ESA Φ-lab — Agentic AI for Earth Observation, Berlin — Oral presentation, Session 2](https://agentic-eo.berlin/assets/slides/oral/2_4.pdf) |
| 2026 | Leonidas Kosmidis, Iker Fernandez Andonegui, and Marc Solé i Bonet (**Barcelona Supercomputing Center** and **Universitat Politècnica de Catalunya**). *FLAP-0: An Interactive Platform for Agentic Earth Observation*. | [ESA Φ-lab — Agentic AI for Earth Observation, Berlin — Featured Demo 20](https://agentic-eo.berlin/assets/slides/oral/2_4.pdf) |
| 2026 | *RISCBench Orchestration Benchmark*. **Project contributors** — Projjal Gupta, Srinidhi Magesh, Dave Ojika, Shreya Mehrotra, and Herman Lam. | [34th ACM/SIGDA International Symposium on Field-Programmable Gate Arrays (FPGA ’26) — Monterey, California, USA](https://dl.acm.org/doi/10.1145/3748173.3779569) |
| 2026 | Maria Nolle, Dave Ojika, Jin Kay Teo, Joel Lee, Aidan Osuch, Lillian Kwon, Eric Lim, Isabella Pier, Salvador Goya Perloiro, Ben Cragin, Paolo D’Alessandro, and Dany Rashwan (**University of Southern California**, **University of California Los Angeles**, **Flapmax**). *Towards a Mission-Aware Space-Edge Extension of Quantum-Centric Supercomputing for Scientific AI*. | [IBM/IEEE CAS-EDS AI Compute Symposium — Accepted poster abstract, IBM T.J. Watson Research Center](https://research.ibm.com/events/ai-compute-symposium-2026) |
| 2025 | Dave Ojika (**Flapmax**) and Shreya Mehrotra (**Altera**). *Mission-Critical AI in Space and Sky: SWaP-Constrained Intelligence With RISC-V-Controlled FPGA SoCs*. | [RISC-V Summit North America — Technical presentation](https://riscvsummit2025.sched.com/event/28OU7/mission-critical-ai-in-space-and-sky-swap-constrained-intelligence-with-risc-v-controlled-fpga-socs-dr-dave-ojika-flapmax-shreya-mehrotra-altera) |

## Contact

info@flapmax.com

https://www.flapkit.org
