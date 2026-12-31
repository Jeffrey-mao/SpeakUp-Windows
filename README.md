# SpeakUp for Windows

**A free, local-first English speaking, interview and IELTS practice trial for Windows.** Built as a personal product project by Jeffrey Mao, with AI-assisted development and real regression testing.

## Download and install

[Download the v29 Windows trial](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v29) (Windows 10/11 x64; approximately 95.5 MB).

1. Download **SpeakUp-Setup-v29-Windows.exe** from the official release and verify its SHA-256 below.
2. Run the installer. A separate Node.js installation is not required. The trial installer is unsigned; Windows may show a SmartScreen warning. Do not disable security software.
3. Open SpeakUp from its normal shortcut and practise immediately, without downloading AI models.
4. For optional free, local speech recognition, AI conversation and voice synthesis, open the model setup wizard. Confirm only the downloads appropriate for your computer. The 1.5B choice is intended for limited-memory hardware; 4B and 9B require more memory/storage. The wizard shows size and licence information and does not download models before consent. Initial model downloads need internet access. No paid cloud API is required.

## What to explore

- 150 lessons / 750 questions (50 everyday scenarios and 100 interview roles). The 300 professional-role questions include specific Chinese context and coaching, with 297 expanded model answers. Five of the 600 new-role question/answer audio sides are verified; the other 595 remain explicitly unavailable.
- 3,842 bilingual glossary entries in 14 categories, with IPA and individual source-quality labels. Search, favourites, flashcards and review. IPA is not an authoritative pronunciation guarantee.
- Chinese/English control-interface toggle, preserving original English learning content.
- 12 IELTS mock sets; 1,244 bundled fixed practice audio clips and 12 authorised real-source listening references; in-page listening, shadowing and local recording review.
- 36 original synthetic VoiceDesign clips; the public default synthetic p335 voice and human/source recordings are labelled separately. No real-person clone, official examiner or accent certification is claimed.
- Optional local AI conversation, speech recognition and synthesis; learning-record storage and supported upgrade/rollback are designed to retain local records.

## Verified development-PC tests

The final distribution source passed 273/275 unit tests (2 platform-specific skips, no failures). The separate personal source passed 274/275 (1 platform skip). Real native and standalone browser checks passed for both editions; encrypted local legacy migration, stale-lock protection, offline unlock and preserved favourites/study-plan actions were exercised with synthetic test data. Native distribution fresh install, repeated launch, v27-to-v29 upgrade, rollback and re-upgrade passed, and all 1,338 embedded payload/runtime files were verified. The actual local 1.5B + Tiny Whisper + Cori pipeline was exercised with synthetic input; speech recognition may mishear words and no response-time guarantee is made. A first multi-gigabyte model download on a different physical PC, every microphone configuration and absolute response times are unverified. See the [release notes](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v29).

IELTS feedback is practice guidance, not an official assessment or a guaranteed band score. Voice output and source licensing notices are included in the distribution. This public repository supplies the trial distribution and documentation only, not personal learning records, recordings, credentials, private-only audio or model weights. Third-party licences remain independent; no blanket re-licensing is asserted.

## Verify download and rollback

File: `SpeakUp-Setup-v29-Windows.exe`  
Size: **95,541,760 bytes**  
SHA-256: `C1315C2AA14FE5DE1B9D8814C340141E11B1860787FEF0435BDF0CCDF60E59AD`

In PowerShell: `Get-FileHash .\SpeakUp-Setup-v29-Windows.exe -Algorithm SHA256`

[Previous v27 release](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v27) and [v26 release](https://github.com/Jeffrey-mao/SpeakUp-Windows/releases/tag/v26) remain available. The installer-supported rollback restores the prior installed payload and preserved records; arbitrary manual downgrades or every machine configuration are not guaranteed.
