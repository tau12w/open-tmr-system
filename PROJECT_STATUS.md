# Project Status — Open TMR System

**Release target:** 0.1.0  
**Status:** Experimental software prototype

## Implemented in this repository
- Offline synthetic demonstration through the Python CLI.
- Structured lesson and cue-association data models.
- Dependency-free WAV marker generation.
- Separate auditory and olfactory cue-association metadata.
- Synthetic session/event timeline and validation outputs.
- Basic EEG and sleep-related metadata abstractions.
- Unit tests for the offline demonstration and generated WAV output.

## Partial or placeholder functionality
- Chapter-to-Audio: interface and placeholder only; no complete chapter summarizer or production TTS pipeline.
- EEG: metadata/interface abstractions only; no hardware acquisition driver or validated signal-processing pipeline.
- Sleep: simulated timeline only; no sleep-stage classification.
- Research data: demonstration data structures only; not a validated participant-data management platform.

## Not implemented
- Automated chapter summarization or semantic AI extraction.
- Production text-to-speech integration.
- Real EEG acquisition from BioAmp EXG Pill.
- REM/SWS classification, spindle detection, or closed-loop cue timing.
- Automated overnight auditory or olfactory cue delivery.
- Smartwatch integration or validated sleep monitoring.

## Scientific status
The software demonstrates data structures and offline synthetic workflows. It does not establish that TMR improves educational memory retention. Synthetic outputs must never be reported as participant observations. The small exploratory project records described in the research materials are not a randomized controlled trial and do not establish causation or modality superiority.
