# Stardive for iPhone · setup and first voice command

[Get Stardive on GitHub](https://github.com/DanielOu1208/stardive) · [Latest release](https://github.com/DanielOu1208/stardive/releases/latest) · [Watch the developer’s demos](https://github.com/DanielOu1208/stardive#stardive)

Start with **“Open Calculator and multiply five by five.”** If you see **25**, you’ve tested voice input, app switching and taps without spending money on a ride or sending a message. The Uber and text sequence in my video is an illustration. I haven’t verified that Stardive can detect your arrival and send a message later.

## What you’ll need

- A Mac with Xcode 27, your Apple account, a USB cable and an iPhone running iOS 27 or later.
- An [OpenRouter API key](https://openrouter.ai/settings/keys) for actions. Apple Speech is an option for voice input. A [Soniox key](https://console.soniox.com/) is optional.
- The source code is free. Your model and transcription providers may charge per use.

**Before you connect anything**, read [what leaves your phone](https://github.com/DanielOu1208/stardive#privacy-and-safety). The action model receives screenshots, on-screen text and your transcript. Your speech provider may receive audio. Close private apps and hide sensitive notifications. A spare phone with no personal accounts is a good place to try this experimental software.

## Set it up

1. **Prepare the phone.** Connect it to your own Mac, unlock it and open Xcode → Window → Devices and Simulators. Follow the project’s instructions to prepare the device and enable Developer Mode.
2. **Get both apps.** Open the [latest release](https://github.com/DanielOu1208/stardive/releases/latest). Download `Stardive.ipa` for voice input and `iCTRLUITests-Runner.ipa` for screen reading and taps. Download the matching `INSTALL.md` and `SHA256SUMS` from the same release.
3. **Verify, sign and install.** Follow the [release installation guide](https://github.com/DanielOu1208/stardive/releases/latest/download/INSTALL.md) to check the files, sign both with your own Apple account and install them. If you prefer to compile locally, use the [source build instructions](https://github.com/DanielOu1208/stardive#build-from-source) instead.
4. **Start the runner and pair.** Use the launch and pairing steps for the version you installed. Only approve requests you initiated. Check the fingerprint against the one on your Mac when prompted. A paired controller can operate the phone.
5. **Connect the model.** In Stardive, open Settings → API Keys → OpenRouter. Paste your key, tap **Test Connection**, then **Save Key**. Keep the key private. A successful connection doesn’t confirm that you have credit for the selected model.
6. **Choose your voice input.** Start with **Automatic** for Actions and **Apple Speech** for Voice input. Leave **Skip action countdowns** off under Settings → Safety.
7. **Make the first request.** Tap **Talk**, allow microphone access and confirm the app’s own pairing request. Leave the app and try the Calculator request above. Watch what the phone does and tap **Stop** when you finish.

## Two more things to try

- “Open Google Translate and translate hello into Japanese.”
- “Open Notes and draft a packing list for a weekend trip. Don’t share it.”

Stay with the phone. By default, Stardive gives you three seconds to cancel **when it recognises a risky action**. It can miss a risk. Use **Cancel** or **Stop** in the Dynamic Island when timing matters. Stopping cannot undo an action that already happened.

## If it gets stuck

| Symptom | What to check |
| --- | --- |
| It hears you but nothing moves | Relaunch the runner from the Mac, especially after an iPhone restart. Check the pairing. |
| The Dynamic Island stays empty | Enable Live Activities in Settings → Apps → Stardive. |
| The model fails after the key test passes | Check your provider balance and model access. Stop Talk before changing models. |

Based on [the developer’s Stardive documentation](https://github.com/DanielOu1208/stardive), checked 19 December 2026. I haven’t tested this installation on a physical iPhone. Follow the release-specific instructions if the steps change.
