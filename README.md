# SCADA Municipal Water Management System (LabVIEW)

A SCADA-based Municipal Water Management System built in LabVIEW, simulating a
realistic water distribution network with real-time monitoring and control. It
uses a client-server architecture over UDP, where a Server VI runs the physical
process simulation and control logic while a Client VI acts as the operator HMI
for sending commands and viewing live status.

## Architecture
The system is split into two independent VIs communicating over UDP on the local
network. This mirrors real SCADA deployments, where the field controller (RTU/PLC)
runs separately from the operator workstation (HMI).

- **Server VI** runs the process simulation, control logic, and alarm evaluation.
  Listens on UDP port 101 for commands, sends status back on port 100.
- **Client VI** is the operator console. Sends control settings on port 101,
  receives and displays status on port 100, and logs everything to a text file.

Data is packed into LabVIEW clusters, serialized with Flatten To String for
transmission, and reconstructed with Unflatten From String on the other end.

### Server VI (four parallel loops)
| Loop | Responsibility |
|------|----------------|
| Process Simulation | Tank level (via shift register), pressure, pump and pipe status |
| UDP Receive | Listens on port 101 for operator control commands |
| UDP Transmit | Bundles system state and sends to client on port 100 |
| Water Quality & Alarms | Simulates pH, Chlorine, Fluoride, Turbidity; checks safe limits |

### Client VI (two parallel loops)
| Loop | Responsibility |
|------|----------------|
| Command Transmission | Reads operator inputs and sends them to the server |
| Status Reception | Displays received data, charts water quality, logs to file |

## Features
- Real-time water tank simulation with configurable fill and usage rates
- Auto and Manual control modes with set-point control
- Live water quality monitoring: pH, Chlorine, Fluoride, Turbidity
- Alarm logic using safe limits drawn from WHO and EPA drinking-water standards
- Bidirectional UDP communication between server and client
- Process mimic HMI: tank, pipe, and pump widgets with color-coded status
- Multi-trace waveform chart of water quality parameters
- Timestamped data logging to a text file for compliance and trend analysis

## How to run
1. On the host PC, run **Server.vi**.
2. On the operator PC, run **Client.vi**.
3. **Running across two different PCs:** set the destination address in the
   Client's UDP Write to the **IP address of the PC running the Server**, instead
   of localhost.
4. **Running on a single PC (testing):** leave the address as **127.0.0.1**
   (localhost) so both VIs talk on the same machine.
5. The server listens on port 101 and sends on port 100; make sure both ports
   are allowed through any firewall.

## Screenshots

**Server VI (process mimic)**
![Server front panel](images/server-front-panel.png)

**Client VI (operator console)**
![Client front panel](images/client-front-panel.png)

## Built with
- LabVIEW 2021 (21.0)
- Built-in UDP networking blocks
- Flatten / Unflatten cluster serialization

## Skills demonstrated
LabVIEW, SCADA, UDP Networking, Industrial Automation, HMI Design, Real-Time Control, Data Logging
