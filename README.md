<h1 align="center">Steven Kuzhipala</h1>

<p align="center">
  Computer Engineering @ UC Irvine &nbsp;·&nbsp; ASIC design, FPGA, optimization, embedded systems and AI
</p>

<p align="center">
  <a href="https://bobbybendola.github.io/"><img src="https://img.shields.io/badge/Website-bobbybendola.github.io-2563eb?style=flat-square" alt="Website"></a>
  <a href="https://www.linkedin.com/in/stevenkuzhipala/"><img src="https://img.shields.io/badge/LinkedIn-stevenkuzhipala-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://devpost.com/steven-k-biji"><img src="https://img.shields.io/badge/Devpost-steven--k--biji-003e54?style=flat-square&logo=devpost&logoColor=white" alt="Devpost"></a>
  <a href="mailto:steven.k.biji@gmail.com"><img src="https://img.shields.io/badge/Email-steven.k.biji@gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## About

I'm a Computer Engineering student at UC Irvine (B.S., Dean's Honor List) who likes building things close to the metal, from RTL and FPGA fabric up to the firmware and software that runs on top of it.

I love to build as much as I love to debug after failing. My goal is to accelerate AI through hardware, and I'm actively looking for opportunities in **ASIC design, RTL, FPGA prototyping, embedded firmware, and SWE!**.

> More detail on my experience, coursework, and photos lives on my site: **[bobbybendola.github.io](https://bobbybendola.github.io/)**

## What I'm interested in

- **ASIC design and RTL**: digital logic, computer architecture, SystemVerilog and Verilog, and verification
- **FPGA prototyping**: bringing designs up on real boards (Artix-7) with AMD Vivado and Vitis
- **Optimization**: scaling matrix multiplication from scratch on CPUs, plus CUDA and parallel computing
- **Embedded systems**: real-time C++ firmware, ESP32 peripherals, sensors, and PCB bring-up
- **Edge AI**: running ML workloads efficiently on constrained hardware

## Currently

- Researching FPGA acceleration of AI workloads with C++ HLS in AMD Vitis, working with Prof. Sitao Huang and PhD researcher Saptarshi Mitra
- Building SystemVerilog deep-learning accelerators on FPGAs
- Scaling matrix multiplication from scratch and benchmarking it on CPU
- Studying parallel computing and CUDA

## Featured projects

### Hardware and FPGA

| Project | What it is |
| --- | --- |
| [**Pipelined_RISC-V**](https://github.com/bobbybendola/Pipelined_RISC-V) | Complete RISC-V processor in Verilog, capable of running real code, ported to a CMOD A7 Artix FPGA. Built up from my earlier non-pipelined design. |
| [**RISC-V-Single-Cycle-Processor**](https://github.com/bobbybendola/RISC-V-Single-Cycle-Processor) | Full single-cycle processor from UCI's EECS 31L (Winter 2026). |
| [**SOC_HLS_Sandbox**](https://github.com/bobbybendola/SOC_HLS_Sandbox) | Independent HLS and FPGA work in C++ using AMD Vitis and Vivado. |

### Embedded systems and robotics

| Project | What it is |
| --- | --- |
| [**FRND**](https://github.com/vrushang1234/FRND) | Drone-deployed emergency mesh network for communication when infrastructure is down. I worked heavily on the WebSocket layer and the on-device edge LLM assistant. |
| [**Micromouse**](https://github.com/shrujansriram/Micromouse) | UCI kit mouse project for the IEEE@UCI Micromouse team: a KiCad template for the mouse PCB with setup guide and git workflow. My team and I are building an autonomous maze-solving mouse for AAMC, from schematic and PCB to firmware. |
| [**Chem-E-Car**](https://github.com/bobbybendola/Chem-E-Car) | C++ embedded control code for UCI's Chem-E Car (fork). |
| [**IEEE_OPS_Capstone_Rover**](https://github.com/bobbybendola/IEEE_OPS_Capstone_Rover) | My modified version of the UCI IEEE OPS rover. |
| [**IEEE_OPS_Mini_MP3_Player**](https://github.com/bobbybendola/IEEE_OPS_Mini_MP3_Player) | Mini MP3 player that reads tracks from an SD card, with real-time play, pause, replay, and track switching. |
| [**IEEE_OPS_Digital-Stopwatch**](https://github.com/bobbybendola/IEEE_OPS_Digital-Stopwatch) | Digital stopwatch built in C++ for the IEEE OPS 25-26 program. |



### Software, ML, and hackathons

| Project | What it is |
| --- | --- |
| [**skyFall**](https://github.com/bobbybendola/skyFall) | Live re-entry tracker built at Cal Hacks 13.0: forecasts when and where decaying satellites come down and which pieces survive, streamed to a 3D globe. SpacetimeDB is the whole backend, and the physics runs as batched PyTorch CUDA kernels on our ASUS Ascent GX10 (NVIDIA GB10 Grace Blackwell AI supercomputer), simulating tens of thousands of futures per object, about 22x faster than the labeled CPU fallback. |
| [**forge**](https://github.com/arjvnv/forge-1st-Place-UC-Berkeley-AI-Hackathon-2026-Redis-track) | 1st place, UC Berkeley AI Hackathon 2026 (Redis track). Clinic staff describe a tool in plain English and forge builds, verifies, and permanently saves it, so clinics without engineers can track overdue patients and run reports. |
| [**Lumines**](https://github.com/bobbybendola/Lumines_AWS_CloudHacks_26) | Built with a team of three at UCI AWS CloudHacks 2026. Turns any address into a real-time solar and carbon impact view on an interactive 3D map, so homeowners can compare themselves with their neighbors and simulate adding panels. Uses AWS Location Service and Bedrock, Google's Solar API, and a React and Flask stack. |
| [**ring-road-market**](https://github.com/bobbybendola/ring-road-market) | Hackathon prototype of a Facebook Marketplace for UCI students. Students sign in with campus credentials, list items or services by location and type, browse current offerings, and message the other party. React frontend with a FastAPI backend, [live here](https://uci-marketplace.vercel.app). |
| [**PipeDefectDectectionModel**](https://github.com/bobbybendola/PipeDefectDectectionModel) | Ultralytics YOLO model trained locally on a public Kaggle dataset for pipe defect detection. |
| [**bobbybendola.github.io**](https://github.com/bobbybendola/bobbybendola.github.io) | Source for my personal website. |

Plenty more is in my [repositories](https://github.com/bobbybendola?tab=repositories).

## Experience

- **FPGA Hardware Acceleration Researcher**: synthesizing and optimizing code with AMD Vivado and C++ HLS in Vitis to accelerate AI workloads on FPGAs
- **Embedded Systems Engineer, UCI AIChE Chem-E Car**: wrote C++ control firmware for color sensors, motor drivers, and linear actuators; designed and assembled the Luminol v1 custom PCB; optimized I2C communication to cut sensor latency by 50%
- **Motor Engineer, UCI ZotSun Solar Racing**: assembled, soldered, and stress-tested motor-contactor PCBs from Altium schematics; integrated high-voltage power across a 96V battery, motor controller, and MPPTs
- **Embedded Engineer, AAMC Micromouse**: building an autonomous maze-solving robot from scratch, from schematic and PCB to firmware
- **Embedded Systems Lab Instructor, UCI IEEE OPS**: teaching low-level C++, ESP32 peripherals, communication protocols, PCB assembly, soldering, and hardware debugging
- **Technical Director, UCI Engineering Student Council**: leading web development for the ESC website and the EScan attendance platform (Next.js, QR-based registration, automated backend)

## Tech stack

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1f2937?style=flat-square)
![Verilog](https://img.shields.io/badge/Verilog-1f2937?style=flat-square)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)

- **FPGA and EDA:** AMD Vivado, AMD Vitis HLS, Artix-7 (CMOD A7), Altium
- **Embedded:** ESP32, I2C, SPI, UART, custom PCB design and bring-up
- **ML and vision:** PyTorch, OpenCV, Ultralytics YOLO

## Get in touch

I'm always open to connect, whether it's hardware, ASIC and FPGA work, or a project idea.

- Website: [bobbybendola.github.io](https://bobbybendola.github.io/)
- LinkedIn: [stevenkuzhipala](https://www.linkedin.com/in/stevenkuzhipala/)
- Email: [steven.k.biji@gmail.com](mailto:steven.k.biji@gmail.com)
