# Architecture

## Core Components

### Logic Engine
Converts natural language instructions to IEC 61131-3 Structured Text.
Input: "Turn on pump when tank level > 80%"
Output: Valid ST code deployable to any IEC-compliant PLC.

### Visual Editor
React Flow-based drag-and-drop interface. Each block maps to a real PLC instruction.

### AI Layer
Uses Claude API for:
- Natural language -> PLC code translation
- Code review and safety checks
- Documentation generation

### Hardware Bridge
OPC-UA server that handles communication to physical PLCs.
Supports: Siemens S7, Allen-Bradley, Mitsubishi Q Series.

## Data Flow

User Input -> AI Parser -> Logic Validator -> ST Code Generator -> Hardware Bridge -> PLC
