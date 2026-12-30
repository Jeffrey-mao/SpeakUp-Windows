# SpeakUp for Windows

**A free, local-first English speaking, interview and IELTS practice trial for Windows.** Built as a personal product project by Jeffrey Mao, with AI-assisted development and real regression testing.

## Download and install

[Download the v27 Windows trial](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v27) (Windows 10/11, x64; approximately 94.6 MB).

1. Download **SpeakUp-Setup-v27-Windows.exe** from the official release assets and verify its SHA-256 below.
2. Run the installer. A separate Node.js installation is not required. This trial installer is unsigned; Windows may show a SmartScreen warning. Do not disable security software.
3. Open SpeakUp from its normal shortcut and practise immediately, without downloading AI models.
4. For free, local live AI conversation, open the optional model setup wizard. Confirm only the downloads suitable for your computer. The 1.5B option is intended for limited-memory hardware, while 4B and 9B need more memory and disk space. The model wizard displays exact choices, sizes and licences, and does not start downloads before consent. Initial downloads require internet access. No cloud API purchase is required.

## What to explore

- 150 lessons / 750 questions (50 daily scenarios, 100 interview roles), including 60 new text-first professional interview lessons. Those new lessons do not yet have prerecorded question/model-answer audio.
- 3,842 professional glossary entries in 14 categories, bilingual definitions and visibly labelled IPA source quality (direct dictionary, assembled or approximate).
- Chinese/English interface switch; the original practice content stays unchanged.
- 12 IELTS mock sets, 1,239 bundled practice audio clips, seven legally attributed real-source listening samples, contextual recording and review inside existing practice modes.
- Optional fully local ASR, language model and voice synthesis. Learning records/recordings are designed to remain on the device and can be protected with local encrypted storage.
- Native installation, supported upgrade/rollback and version-scoped normal shutdown.

IELTS feedback is practice guidance, not an official assessment or guaranteed band score. Synthetic speech is labelled, not a real-person clone; the real-source CC BY 4.0, public-domain and CC0 recordings retain individual attribution and licences, as documented in the distribution.

## Testing and limitations

The v27 development-PC installer was verified with 1,328 actual payload/runtime SHA checks, fresh installation, repeated launch, upgrade, rollback, long-path preflight failure, synthetic record preservation, real Chrome workflows, full-capacity encryption and actual local speech/model tests. A separate personal-source regression suite passed 274 checks with 1 platform-specific skip, not a claim of exhaustive distribution coverage. The final wizard was exercised with simulated 4/7/16 GiB hardware and no unapproved download. Fresh multi-gigabyte downloads on another physical computer, all microphones, and absolute real-time response speed remain unverified. See the [v27 release notes](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v27) for detailed limits.

This independent public repository contains the trial distribution and documentation only. Private development history, personal learning records/recordings, credentials, private-only source media and optional model weights are not distributed. Third-party licences are separate; no blanket re-licensing is asserted.

## Verify download and rollback

File: `SpeakUp-Setup-v27-Windows.exe`  
Size: **94,554,624 bytes**  
SHA-256: `9FA62ED73D75D441BE075CE227E837438AAF96D7A30D879C683A762A39602A8B`

In PowerShell: `Get-FileHash .\SpeakUp-Setup-v27-Windows.exe -Algorithm SHA256`

[Previous Windows v26 release](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v26) remains available for rollback. The local installer supports reverting an installed previous version without deleting learning records.
