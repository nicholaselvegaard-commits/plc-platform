# PLC Platform

> TIA Portal, but 10x simpler. AI that understands ladder logic.

A modern PLC programming environment built for engineers who don't want to spend 3 hours writing what should be a 10-minute program.

## What it does

- Write PLC logic in plain language -> AI translates to structured text
- Works with all major PLC brands (Siemens, Rockwell, Mitsubishi, Schneider)
- Visual logic builder with real-time simulation
- One-click deploy to hardware

## Market

Industrial automation software is a $3B market growing 8% YoY. TIA Portal costs $5000/seat and requires months of training. We're building the Figma of PLC programming.

## Tech Stack

- **Frontend**: Next.js + React Flow (visual logic editor)
- **Backend**: FastAPI + Python
- **AI**: Claude API for natural language -> structured text
- **Simulation**: Custom PLC runtime in Rust
- **Connectivity**: OPC-UA, Modbus, EtherNet/IP

## Status

Early development -- core logic engine in progress.

## Contact

Nicholas Elvegaard -- nicholas.elvegaard@gmail.com
