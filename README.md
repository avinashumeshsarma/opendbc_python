# opendbc-python

Lightweight standalone CAN parser and packer extracted from comma.ai opendbc.

---

## Overview

This project provides a minimal, dependency-free Python implementation for:

- Parsing CAN messages using DBC files
- Encoding CAN messages
- Handling checksums (Toyota, Honda, etc.)

It is designed to be simple, portable, and compatible with Python 3.10 without requiring Cython or SCons.

---

## Features

- Pure Python implementation
- No dependency on opendbc.car
- No Cython or SCons build system
- Works with standard .dbc files
- Supports:
  - Signal decoding
  - Signal encoding
  - Checksum validation

---

## Project Structure

opendbc/
  can/        # parser, packer, dbc logic
  dbc/        # DBC files

---

## Installation

Clone the repository:

git clone https://github.com/avinashumeshsarma/opendbc-python.git
cd opendbc-python

(Optional)

pip install -r requirements.txt

---

## Usage

Initialize Parser:

from opendbc.can.parser import CANParser

parser = CANParser(
    "toyota_prius_2010_pt",
    [("STEER_ANGLE_SENSOR", 50)],
    0
)

---

Initialize Packer:

from opendbc.can.packer import CANPacker

packer = CANPacker("toyota_prius_2010_pt")

---

## Adding DBC Files

Place additional .dbc files inside:

opendbc/dbc/

Then reference them by name (without .dbc extension):

parser = CANParser("my_custom_dbc", [...], 0)

---

## Notes

- Only the CAN parsing and packing layer is included
- Car-specific logic (opendbc.car) has been removed
- Generator-based DBCs are not supported
- Some checksum behavior depends on DBC naming (e.g., toyota_ prefix)

---

## Use Cases

- CAN signal decoding for robotics or automotive projects
- ROS2 integration
- Simulation and testing
- Rapid prototyping without full opendbc dependency

---

## Credits

Based on the original project:
https://github.com/commaai/opendbc

---

## License

MIT License