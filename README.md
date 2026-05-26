# 🇧🇩 Deepin Linux Avro (Bangla) Setup

A simple, fast guide to installing and activating the Avro Phonetic keyboard layout on Deepin Linux OS.

## 1. Installation Command
Run this command to pull the required components from the repositories and refresh the framework:

```bash
sudo apt update && sudo apt install -y ibus ibus-avro gjs && ibus restart

ibus-daemon -drx && ibus-setup
