# VOISACE Speech Noise Reduction | Evaluation Guide

Compare speech against traffic, wind and public transport noise. Listen for consonants during noise bursts and changes in the voice between words.

**Explore VOISACE:** [Try the free audio processing demo](https://www.voisace.com/audio-demo?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=noise_reduction_readme) · [Explore embedded acoustic AI products](https://www.voisace.com/products?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=noise_reduction_readme) · [Request an engineering evaluation or quote](https://www.voisace.com/contact?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=noise_reduction_readme&requestType=audio-sample-processing&subject=Speech%20noise%20reduction%20evaluation#eval-form)

<!-- VAMP_REPOSITORY_COVER_START -->
<p align="center">
  <img src="GitHub_Cover.png" alt="Voisace AI Noise Reduction Demo" width="680">
</p>
<!-- VAMP_REPOSITORY_COVER_END -->

## Start here

[Watch the multilingual noise reduction example](https://www.youtube.com/watch?v=ZRRg-EBD5YI)

| Sample | Published |
| --- | --- |
| [Greek Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-C5FC82802F-Voisace_Noise_Reduction_Demo_-_Greek_Bus_Noise.md) | 2026-12-12 |
| [German Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-97AFDE80B1-Voisace_Noise_Reduction_Demo_-_German_Bus_Noise.md) | 2026-12-11 |
| [Spanish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-B4DAA1ECFA-Voisace_Noise_Reduction_Demo_-_Spanish_Wind_Noise.md) | 2026-12-10 |
| [Dutch Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-84B8BB2F59-Voisace_Noise_Reduction_Demo_-_Dutch_Bus_Noise.md) | 2026-12-09 |

## Listen for speech quality under noise

| Recording | What to compare at a fixed playback level |
| --- | --- |
| [Greek · bus](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-C5FC82802F-Voisace_Noise_Reduction_Demo_-_Greek_Bus_Noise.md) | Listen to the engine noise during a pause, then check the first syllable when speech resumes. |
| [Spanish · wind](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-B4DAA1ECFA-Voisace_Noise_Reduction_Demo_-_Spanish_Wind_Noise.md) | Replay a gust that overlaps speech. Check whether quiet consonants remain audible and the voice sounds natural. |

Compare the original and processed segments within each recording. Note both residual noise and any loss of speech detail. A quieter pause alone cannot establish better intelligibility.

## Evaluate on your device

[Request a noise reduction evaluation](https://www.voisace.com/contact?utm_source=github&utm_medium=referral&utm_campaign=acoustic_ai_demo&utm_content=noise_reduction_readme&requestType=audio-sample-processing&subject=Speech%20noise%20reduction%20evaluation#eval-form). Include a sample ID and timestamp, what you heard, and what you expected. For device integration, add the target processor, sample rate, microphone layout, noise source and typical operating conditions, and latency budget. Share only recordings you have permission to use.

## VAMP Demo Archive

- 2027-01-02: [Voisace Noise Reduction Demo - French Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-11717BC820-Voisace_Noise_Reduction_Demo_-_French_Wind_Noise.md) - `VLIB-11717BC820`
- 2027-01-01: [Voisace Noise Reduction Demo - Dutch Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-4C4D6D6D63-Voisace_Noise_Reduction_Demo_-_Dutch_Bus_Noise.md) - `VLIB-4C4D6D6D63`
- 2026-12-31: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-0D56191359-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-0D56191359`
- 2026-12-30: [Voisace Noise Reduction Demo - Arabic Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-7FB1C35780-Voisace_Noise_Reduction_Demo_-_Arabic_Bus_Noise.md) - `VLIB-7FB1C35780`
- 2026-12-29: [Voisace Noise Reduction Demo - Greek Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-8BB8FF2857-Voisace_Noise_Reduction_Demo_-_Greek_Real-world_Noise.md) - `VLIB-8BB8FF2857`
- 2026-12-28: [Voisace Noise Reduction Demo - Finnish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-5A5F76E3CC-Voisace_Noise_Reduction_Demo_-_Finnish_Bus_Noise.md) - `VLIB-5A5F76E3CC`
- 2026-12-27: [Voisace Noise Reduction Demo - Swedish Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-1AF82C2810-Voisace_Noise_Reduction_Demo_-_Swedish_Real-world_Noise.md) - `VIN-1AF82C2810`
- 2026-12-26: [Voisace Noise Reduction Demo - Spanish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-52386BE0B9-Voisace_Noise_Reduction_Demo_-_Spanish_Bus_Noise.md) - `VIN-52386BE0B9`
- 2026-12-25: [Voisace Noise Reduction Demo - Dutch Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-CE1020A730-Voisace_Noise_Reduction_Demo_-_Dutch_Wind_Noise.md) - `VLIB-CE1020A730`
- 2026-12-24: [Voisace Noise Reduction Demo - Russian Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-AA88ECA429-Voisace_Noise_Reduction_Demo_-_Russian_Real-world_Noise.md) - `VIN-AA88ECA429`
- 2026-12-23: [Voisace Noise Reduction Demo - Turkish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-34F0D69D46-Voisace_Noise_Reduction_Demo_-_Turkish_Wind_Noise.md) - `VIN-34F0D69D46`
- 2026-12-22: [Voisace Noise Reduction Demo - Arabic Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-4BB038320F-Voisace_Noise_Reduction_Demo_-_Arabic_Bus_Noise.md) - `VLIB-4BB038320F`
- 2026-12-21: [Voisace Noise Reduction Demo - Finnish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-5EFD9B14EA-Voisace_Noise_Reduction_Demo_-_Finnish_Bus_Noise.md) - `VLIB-5EFD9B14EA`
- 2026-12-20: [Voisace Noise Reduction Demo - Czech Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-A581D3C251-Voisace_Noise_Reduction_Demo_-_Czech_Real-world_Noise.md) - `VLIB-A581D3C251`
- 2026-12-19: [Voisace Noise Reduction Demo - German Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-699AAA5419-Voisace_Noise_Reduction_Demo_-_German_Bus_Noise.md) - `VLIB-699AAA5419`
- 2026-12-17: [Voisace Noise Reduction Demo - Spanish Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-C4007F95DE-Voisace_Noise_Reduction_Demo_-_Spanish_Real-world_Noise.md) - `VIN-C4007F95DE`
- 2026-12-16: [Voisace Noise Reduction Demo - Dutch Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-DE320CF78F-Voisace_Noise_Reduction_Demo_-_Dutch_Bus_Noise.md) - `VLIB-DE320CF78F`
- 2026-12-15: [Voisace Noise Reduction Demo - Russian Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-6681426E3D-Voisace_Noise_Reduction_Demo_-_Russian_Wind_Noise.md) - `VIN-6681426E3D`
- 2026-12-14: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-3108EA604C-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-3108EA604C`
- 2026-12-13: [Voisace Noise Reduction Demo - Danish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-C985151151-Voisace_Noise_Reduction_Demo_-_Danish_Wind_Noise.md) - `VLIB-C985151151`
- 2026-12-12: [Voisace Noise Reduction Demo - Greek Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-C5FC82802F-Voisace_Noise_Reduction_Demo_-_Greek_Bus_Noise.md) - `VLIB-C5FC82802F`
- 2026-12-11: [Voisace Noise Reduction Demo - German Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-97AFDE80B1-Voisace_Noise_Reduction_Demo_-_German_Bus_Noise.md) - `VLIB-97AFDE80B1`
- 2026-12-10: [Voisace Noise Reduction Demo - Spanish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-B4DAA1ECFA-Voisace_Noise_Reduction_Demo_-_Spanish_Wind_Noise.md) - `VIN-B4DAA1ECFA`
- 2026-12-09: [Voisace Noise Reduction Demo - Dutch Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-84B8BB2F59-Voisace_Noise_Reduction_Demo_-_Dutch_Bus_Noise.md) - `VLIB-84B8BB2F59`
- 2026-12-08: [Voisace Noise Reduction Demo - Russian Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-2FA6A50DCD-Voisace_Noise_Reduction_Demo_-_Russian_Real-world_Noise.md) - `VIN-2FA6A50DCD`
- 2026-12-07: [Voisace Noise Reduction Demo - Arabic Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-02DA235CE7-Voisace_Noise_Reduction_Demo_-_Arabic_Bus_Noise.md) - `VLIB-02DA235CE7`
- 2026-12-06: [Voisace Noise Reduction Demo - Finnish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-0EB5DE160E-Voisace_Noise_Reduction_Demo_-_Finnish_Bus_Noise.md) - `VLIB-0EB5DE160E`
- 2026-12-04: [Voisace Noise Reduction Demo - Swedish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-19A43D928A-Voisace_Noise_Reduction_Demo_-_Swedish_Bus_Noise.md) - `VIN-19A43D928A`
- 2026-12-03: [Voisace Noise Reduction Demo - French Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-EC35F81565-Voisace_Noise_Reduction_Demo_-_French_Subway_Noise.md) - `VLIB-EC35F81565`
- 2026-12-02: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-3CF62D700A-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-3CF62D700A`
- 2026-11-29: [Voisace Noise Reduction Demo - Danish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-2066A92E65-Voisace_Noise_Reduction_Demo_-_Danish_Bus_Noise.md) - `VLIB-2066A92E65`
- 2026-11-28: [Voisace Noise Reduction Demo - Greek Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-1D4F77BA90-Voisace_Noise_Reduction_Demo_-_Greek_Subway_Noise.md) - `VLIB-1D4F77BA90`
- 2026-11-27: [Voisace Noise Reduction Demo - Czech Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-A42060EDFA-Voisace_Noise_Reduction_Demo_-_Czech_Bus_Noise.md) - `VLIB-A42060EDFA`
- 2026-11-24: [Voisace Noise Reduction Demo - Swedish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-33F07A1AB6-Voisace_Noise_Reduction_Demo_-_Swedish_Bus_Noise.md) - `VIN-33F07A1AB6`
- 2026-11-23: [Voisace Noise Reduction Demo - Turkish Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-6D05BEB48A-Voisace_Noise_Reduction_Demo_-_Turkish_Subway_Noise.md) - `VIN-6D05BEB48A`
- 2026-11-22: [Voisace Noise Reduction Demo - Arabic Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-6E85E9B0D4-Voisace_Noise_Reduction_Demo_-_Arabic_Bus_Noise.md) - `VLIB-6E85E9B0D4`
- 2026-11-21: [Voisace Noise Reduction Demo - Greek Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-77FD1C4A1C-Voisace_Noise_Reduction_Demo_-_Greek_Subway_Noise.md) - `VLIB-77FD1C4A1C`
- 2026-11-20: [Voisace Noise Reduction Demo - Finnish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-BE6FF1FE9C-Voisace_Noise_Reduction_Demo_-_Finnish_Wind_Noise.md) - `VLIB-BE6FF1FE9C`
- 2026-11-19: [Voisace Noise Reduction Demo - Czech Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-291C0AFA14-Voisace_Noise_Reduction_Demo_-_Czech_Bus_Noise.md) - `VLIB-291C0AFA14`
- 2026-11-18: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-89445871C9-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-89445871C9`
- 2026-11-17: [Voisace Noise Reduction Demo - Dutch Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-156365A621-Voisace_Noise_Reduction_Demo_-_Dutch_Subway_Noise.md) - `VLIB-156365A621`
- 2026-11-16: [Voisace Noise Reduction Demo - Russian Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-4878F5A97D-Voisace_Noise_Reduction_Demo_-_Russian_Bus_Noise.md) - `VIN-4878F5A97D`
- 2026-11-15: [Voisace Noise Reduction Demo - Spanish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-044D6DB7EB-Voisace_Noise_Reduction_Demo_-_Spanish_Wind_Noise.md) - `VIN-044D6DB7EB`
- 2026-11-14: [Voisace Noise Reduction Demo - Finnish Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-AAEF6816F9-Voisace_Noise_Reduction_Demo_-_Finnish_Subway_Noise.md) - `VLIB-AAEF6816F9`
- 2026-11-12: [Voisace Noise Reduction Demo - German Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-91D554BC95-Voisace_Noise_Reduction_Demo_-_German_Bus_Noise.md) - `VLIB-91D554BC95`
- 2026-11-11: [Voisace Noise Reduction Demo - Czech Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-D13F1F49CA-Voisace_Noise_Reduction_Demo_-_Czech_Real-world_Noise.md) - `VLIB-D13F1F49CA`
- 2026-11-10: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-4CA1B3779D-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-4CA1B3779D`
- 2026-11-09: [Voisace Noise Reduction Demo - Dutch Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-387FAECA60-Voisace_Noise_Reduction_Demo_-_Dutch_Subway_Noise.md) - `VLIB-387FAECA60`
- 2026-11-09: [Voisace Noise Reduction Demo - Russian Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-9917B52CAF-Voisace_Noise_Reduction_Demo_-_Russian_Bus_Noise.md) - `VIN-9917B52CAF`
- 2026-11-07: [Voisace Noise Reduction Demo - Finnish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-4A4E2C0C25-Voisace_Noise_Reduction_Demo_-_Finnish_Bus_Noise.md) - `VLIB-4A4E2C0C25`
- 2026-11-05: [Voisace Noise Reduction Demo - German Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-A644FFCD9E-Voisace_Noise_Reduction_Demo_-_German_Wind_Noise.md) - `VLIB-A644FFCD9E`
- 2026-11-04: [Voisace Noise Reduction Demo - Czech Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-64722C12A3-Voisace_Noise_Reduction_Demo_-_Czech_Bus_Noise.md) - `VLIB-64722C12A3`
- 2026-11-03: [Voisace Noise Reduction Demo - Turkish Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-B61A872637-Voisace_Noise_Reduction_Demo_-_Turkish_Subway_Noise.md) - `VIN-B61A872637`
- 2026-11-02: [Voisace Noise Reduction Demo - Swedish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-07803D08DB-Voisace_Noise_Reduction_Demo_-_Swedish_Bus_Noise.md) - `VIN-07803D08DB`
- 2026-11-01: [Voisace Noise Reduction Demo - Russian Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-9B15E338E8-Voisace_Noise_Reduction_Demo_-_Russian_Running_Water_Noise.md) - `VIN-9B15E338E8`
- 2026-10-31: [Voisace Noise Reduction Demo - Arabic Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-2417E732B0-Voisace_Noise_Reduction_Demo_-_Arabic_Subway_Noise.md) - `VLIB-2417E732B0`
- 2026-10-30: [Voisace Noise Reduction Demo - Danish Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-2A9F610EE4-Voisace_Noise_Reduction_Demo_-_Danish_Real-world_Noise.md) - `VLIB-2A9F610EE4`
- 2026-10-29: [Voisace Noise Reduction Demo - Spanish Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-4DEF12390D-Voisace_Noise_Reduction_Demo_-_Spanish_Real-world_Noise.md) - `VIN-4DEF12390D`
- 2026-10-27: [Voisace Noise Reduction Demo - French Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-BE6108BBEE-Voisace_Noise_Reduction_Demo_-_French_Subway_Noise.md) - `VLIB-BE6108BBEE`
- 2026-10-26: [Voisace Noise Reduction Demo - Czech Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-4973CFD68B-Voisace_Noise_Reduction_Demo_-_Czech_Bus_Noise.md) - `VLIB-4973CFD68B`
- 2026-10-25: [Voisace Noise Reduction Demo - Russian Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-0B6877A72E-Voisace_Noise_Reduction_Demo_-_Russian_Running_Water_Noise.md) - `VIN-0B6877A72E`
- 2026-10-24: [Voisace Noise Reduction Demo - Dutch Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-23A7A26D3E-Voisace_Noise_Reduction_Demo_-_Dutch_Bus_Noise.md) - `VLIB-23A7A26D3E`
- 2026-10-23: [Voisace Noise Reduction Demo - Greek Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-6A60BC9ABF-Voisace_Noise_Reduction_Demo_-_Greek_Subway_Noise.md) - `VLIB-6A60BC9ABF`
- 2026-10-22: [Voisace Noise Reduction Demo - Finnish Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-CC92F006B9-Voisace_Noise_Reduction_Demo_-_Finnish_Running_Water_Noise.md) - `VLIB-CC92F006B9`
- 2026-10-21: [Voisace Noise Reduction Demo - Spanish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-D63C2EC8E1-Voisace_Noise_Reduction_Demo_-_Spanish_Bus_Noise.md) - `VIN-D63C2EC8E1`
- 2026-10-20: [Voisace Noise Reduction Demo - French Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-B85A70EEAC-Voisace_Noise_Reduction_Demo_-_French_Subway_Noise.md) - `VLIB-B85A70EEAC`
- 2026-10-16: [Voisace Noise Reduction Demo - Czech Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-04645B5397-Voisace_Noise_Reduction_Demo_-_Czech_Wind_Noise.md) - `VLIB-04645B5397`
- 2026-10-15: [Voisace Noise Reduction Demo - Turkish Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-1D37B5A362-Voisace_Noise_Reduction_Demo_-_Turkish_Subway_Noise.md) - `VIN-1D37B5A362`
- 2026-10-13: [Voisace Noise Reduction Demo - Greek Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-AF769DDF79-Voisace_Noise_Reduction_Demo_-_Greek_Bus_Noise.md) - `VLIB-AF769DDF79`
- 2026-10-12: [Voisace Noise Reduction Demo - Arabic Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-5FEC325B67-Voisace_Noise_Reduction_Demo_-_Arabic_Subway_Noise.md) - `VLIB-5FEC325B67`
- 2026-10-09: [Voisace Noise Reduction Demo - Spanish Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-2A79CDC343-Voisace_Noise_Reduction_Demo_-_Spanish_Wind_Noise.md) - `VIN-2A79CDC343`
- 2026-10-08: [Voisace Noise Reduction Demo - German Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-BD2A9D6625-Voisace_Noise_Reduction_Demo_-_German_Real-world_Noise.md) - `VLIB-BD2A9D6625`
- 2026-10-07: [Voisace Noise Reduction Demo - Czech Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-08B404AC91-Voisace_Noise_Reduction_Demo_-_Czech_Bus_Noise.md) - `VLIB-08B404AC91`
- 2026-09-28: [Voisace Noise Reduction Demo - Dutch Outdoor Nature Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-60004222F7-Voisace_Noise_Reduction_Demo_-_Dutch_Outdoor_Nature_Noise.md) - `VLIB-60004222F7`
- 2026-09-27: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-89858404D0-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-89858404D0`
- 2026-09-26: [Voisace Noise Reduction Demo - Finnish Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-CD5B0DB80C-Voisace_Noise_Reduction_Demo_-_Finnish_Running_Water_Noise.md) - `VLIB-CD5B0DB80C`
- 2026-09-25: [Voisace Noise Reduction Demo - Arabic Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-5E817AE7DA-Voisace_Noise_Reduction_Demo_-_Arabic_Subway_Noise.md) - `VLIB-5E817AE7DA`
- 2026-09-24: [Voisace Noise Reduction Demo - Spanish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-EA20014ACB-Voisace_Noise_Reduction_Demo_-_Spanish_Bus_Noise.md) - `VIN-EA20014ACB`
- 2026-09-23: [Voisace Noise Reduction Demo - German Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-14ED677293-Voisace_Noise_Reduction_Demo_-_German_Real-world_Noise.md) - `VLIB-14ED677293`
- 2026-09-22: [Voisace Noise Reduction Demo - Dutch Outdoor Nature Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-26C1A37FA8-Voisace_Noise_Reduction_Demo_-_Dutch_Outdoor_Nature_Noise.md) - `VLIB-26C1A37FA8`
- 2026-09-21: [Voisace Noise Reduction Demo - Czech Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-EC0D2D2EAB-Voisace_Noise_Reduction_Demo_-_Czech_Subway_Noise.md) - `VLIB-EC0D2D2EAB`
- 2026-09-20: [Voisace Noise Reduction Demo - Turkish Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-45EA210912-Voisace_Noise_Reduction_Demo_-_Turkish_Running_Water_Noise.md) - `VIN-45EA210912`
- 2026-09-18: [Voisace Noise Reduction Demo - Finnish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-3D90A17CBD-Voisace_Noise_Reduction_Demo_-_Finnish_Bus_Noise.md) - `VLIB-3D90A17CBD`
- 2026-09-17: [Voisace Noise Reduction Demo - Arabic Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-1BE43C66F2-Voisace_Noise_Reduction_Demo_-_Arabic_Subway_Noise.md) - `VLIB-1BE43C66F2`
- 2026-09-04: [Voisace Noise Reduction Demo - Spanish Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-E916F43279-Voisace_Noise_Reduction_Demo_-_Spanish_Real-world_Noise.md) - `VIN-E916F43279`
- 2026-09-02: [Voisace Noise Reduction Demo - French Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-650C60A086-Voisace_Noise_Reduction_Demo_-_French_Bus_Noise.md) - `VLIB-650C60A086`
- 2026-08-31: [Voisace Noise Reduction Demo - Dutch Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-9015BD1F4E-Voisace_Noise_Reduction_Demo_-_Dutch_Running_Water_Noise.md) - `VLIB-9015BD1F4E`
- 2026-08-30: [Voisace Noise Reduction Demo - Turkish Outdoor Nature Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-69C5E6E1F5-Voisace_Noise_Reduction_Demo_-_Turkish_Outdoor_Nature_Noise.md) - `VIN-69C5E6E1F5`
- 2026-08-29: [Voisace Noise Reduction Demo - Greek Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-7A46F4E00B-Voisace_Noise_Reduction_Demo_-_Greek_Bus_Noise.md) - `VLIB-7A46F4E00B`
- 2026-08-28: [Voisace Noise Reduction Demo - Arabic Real-world Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-7910EF336D-Voisace_Noise_Reduction_Demo_-_Arabic_Real-world_Noise.md) - `VLIB-7910EF336D`
- 2026-08-27: [Voisace Noise Reduction Demo - Swedish Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-815020F4BA-Voisace_Noise_Reduction_Demo_-_Swedish_Subway_Noise.md) - `VIN-815020F4BA`
- 2026-08-25: [Voisace Noise Reduction Demo - Danish Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-8F41C13D4A-Voisace_Noise_Reduction_Demo_-_Danish_Running_Water_Noise.md) - `VLIB-8F41C13D4A`
- 2026-08-24: [Voisace Noise Reduction Demo - Spanish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-BD4EE99B7B-Voisace_Noise_Reduction_Demo_-_Spanish_Bus_Noise.md) - `VIN-BD4EE99B7B`
- 2026-08-19: [Voisace Noise Reduction Demo - Turkish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-7375CB2CE3-Voisace_Noise_Reduction_Demo_-_Turkish_Bus_Noise.md) - `VIN-7375CB2CE3`
- 2026-08-18: [Voisace Noise Reduction Demo - Czech Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-A9BB188B9D-Voisace_Noise_Reduction_Demo_-_Czech_Subway_Noise.md) - `VLIB-A9BB188B9D`
- 2026-08-17: [Voisace Noise Reduction Demo - Russian Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-AABEB22294-Voisace_Noise_Reduction_Demo_-_Russian_Running_Water_Noise.md) - `VIN-AABEB22294`
- 2026-08-16: [Voisace Noise Reduction Demo - Finnish Outdoor Nature Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-3D5ED29583-Voisace_Noise_Reduction_Demo_-_Finnish_Outdoor_Nature_Noise.md) - `VLIB-3D5ED29583`
- 2026-08-14: [Voisace Noise Reduction Demo - Swedish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-40298F91ED-Voisace_Noise_Reduction_Demo_-_Swedish_Bus_Noise.md) - `VIN-40298F91ED`
- 2026-08-13: [Voisace Noise Reduction Demo - Spanish Subway Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-1DB8B7B607-Voisace_Noise_Reduction_Demo_-_Spanish_Subway_Noise.md) - `VIN-1DB8B7B607`
- 2026-08-12: [Voisace Noise Reduction Demo - German Outdoor Nature Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-C7CEE3086A-Voisace_Noise_Reduction_Demo_-_German_Outdoor_Nature_Noise.md) - `VLIB-C7CEE3086A`
- 2026-08-11: [Voisace Noise Reduction Demo - Turkish Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-3E4DBF3D4E-Voisace_Noise_Reduction_Demo_-_Turkish_Running_Water_Noise.md) - `VIN-3E4DBF3D4E`
- 2026-08-08: [Voisace Noise Reduction Demo - Russian Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-25C4427D35-Voisace_Noise_Reduction_Demo_-_Russian_Bus_Noise.md) - `VIN-25C4427D35`
- 2026-08-07: [Voisace Acoustic AI Noise Reduction Demo 01](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-82BBFCEA8C-Voisace_Acoustic_AI_Noise_Reduction_Demo_01.md) - `VLIB-82BBFCEA8C`
- 2026-07-09: [Voisace Noise Reduction Demo - Swedish Running Water Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-CF34C58EF3-Voisace_Noise_Reduction_Demo_-_Swedish_Running_Water_Noise.md) - `VIN-CF34C58EF3`
- 2026-07-07: [Voisace Noise Reduction Demo - Spanish Bus Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-28EF67A6CA-Voisace_Noise_Reduction_Demo_-_Spanish_Bus_Noise.md) - `VIN-28EF67A6CA`
- 2026-07-06: [Voisace Noise Reduction Demo - Russian Wind Noise](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VIN-E9C9A7E9DF-Voisace_Noise_Reduction_Demo_-_Russian_Wind_Noise.md) - `VIN-E9C9A7E9DF`
- 2026-07-03: [Voisace Acoustic AI Noise Reduction Demo 02](https://github.com/VOISACEAI/Voisace-AI-Noise-Reduction-Demo/blob/main/demos/VLIB-FFDFBC65DE-Voisace_Acoustic_AI_Noise_Reduction_Demo_02.md) - `VLIB-FFDFBC65DE`
