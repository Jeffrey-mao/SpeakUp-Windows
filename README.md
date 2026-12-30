# SpeakUp for Windows

**A local-first English speaking, interview and IELTS practice application.** Built as a personal product project by Jeffrey Mao, with AI-assisted development, testing and iterative product improvements.

## Try the Windows application

[Download the latest Windows trial installer](../../releases/latest) (Windows 10/11, 64-bit; approximately 94 MB).

1. Download **SpeakUp-Setup-v26-Windows.exe** from the v26 release assets.
2. Run the installer and follow the on-screen instructions. A separate Node.js installation is not required.
3. Open SpeakUp from the desktop/start menu and try the lessons, vocabulary, mock interview and IELTS speaking practice.
4. For live AI conversation, use the optional local-model setup wizard. Select a model appropriate for your PC and allow the free model download to complete. Basic exercises and included audio work without models. Download sizes and hardware requirements vary; allow several GB of free disk space and adequate RAM.

The trial is free. Initial model downloads require internet access. Models run locally; the app is designed to keep personal learning records and recordings on the user's own device. The installer is unsigned; Windows may show a SmartScreen warning. Only use the official asset from this repository and verify its SHA-256 if needed. Do not disable your security software.

## What to explore

- English speaking, interview and IELTS Part 1, 2 and 3 practice
- 90 lessons, 450 questions, 12 IELTS practice sets, an offline audio library, and a categorized vocabulary notebook
- Recording, playback and feedback workflows
- Local AI conversation using speech recognition, language models and text-to-speech when the optional models are configured
- Windows installer with upgrade and rollback workflows

IELTS feedback is for practice, not an official assessment or guaranteed band score.

## Engineering and iteration

SpeakUp is an AI-assisted software product project. I define requirements, prioritize fixes, direct implementation and review real test results. The Windows v26 release candidate passed 271 automated personal-edition checks and 273 distribution-edition checks, with 43 and 9 additional real Chrome workflow checks respectively. Installation, upgrade and rollback were tested on the development PC. Fresh model downloads on another physical device and compatibility with every microphone/PC are not guaranteed.

The project demonstrates local-first software, asynchronous audio workflows, model setup, privacy-conscious design, accessibility and regression testing. It remains under active development.

This independent public repository contains the trial distribution and documentation only. My private development history, personal recordings, credentials and learning records are not included.

## Verify download

File: SpeakUp-Setup-v26-Windows.exe  
Size: 93,654,016 bytes  
SHA-256: 9C5EEA1774E98F3E1F2A48E6BD5E4BE3143EAB8C90F49E8F91A25AFC14BE8E8C

In PowerShell: `Get-FileHash .\SpeakUp-Setup-v26-Windows.exe -Algorithm SHA256`

Build: v26.