# Ren Tape

[Download Ren Tape](https://github.com/javelinmaxx/J-SONIC-RenTape/releases/latest) · [Suite](https://github.com/javelinmaxx/J-SONIC-Processor-Suite) · [Build guide](https://github.com/javelinmaxx/J-SONIC-Processor-Suite/blob/master/docs/BUILDING.md)

**Build from this repository** with Git, Python 3.9+, CMake 3.22+ and the
platform dependencies in the build guide. Run `python3 bootstrap.py` (Windows:
`py -3 bootstrap.py`). This builds your local source as VST3 and, on macOS, AU.
It fetches the suite infrastructure without sibling plugins and prints the output
paths. Use `--suite-ref <commit>` to pin a suite revision or `--configure-only`
to skip compilation. Rerun after editing sources. The disposable checkout and
build files live under `build/bootstrap/`.

**Alternatively**, build this project in the suite at `projects/RenTape`. The parent checkout provides
JUCE, shared DSP and UI components, and plugin versions. Run build commands from
the suite root.

```sh
git clone --recurse-submodules --shallow-submodules --depth 1 https://github.com/javelinmaxx/J-SONIC-Processor-Suite.git
cd J-SONIC-Processor-Suite
cmake -S projects/RenTape -B build/RenTape -DCMAKE_BUILD_TYPE=Release
cmake --build build/RenTape --config Release --target RenTape_VST3
```

Ren Tape combines oversampled magnetic saturation with tape transport and playback coloring. It shares Core Drive, DC Bias, Response, Mix and Output parameter definitions with Ren Transformer. Each instance stores its own settings.

![Ren Tape editor](https://raw.githubusercontent.com/javelinmaxx/J-SONIC-Processor-Suite/master/docs/ui-refresh/RenTape.png)

## Record

- **Core Drive** pushes the signal into the magnetic transfer curve. **DC Bias** shifts its operating point to create asymmetric distortion.
- **Response** fades in hysteresis, playback losses and head resonance. At zero the drive remains active. Set Wow and Flutter to zero and set Hiss to zero to isolate the static drive.
- **Speed** moves the playback head resonance and changes treble loss. Try 30 inches per second for brighter playback or 7.5 for a darker sound.
- **Head Bump** sets the strength of the low-frequency playback resonance.

- **Hiss** adds independent noise to each wet channel from silence to the original maximum.

## Playback

**Wow** introduces slow pitch drift. **Flutter** adds faster speed variation. **Wear** increases high-frequency loss and uneven contact. **Tape Type** selects Normal (original), Chrome or Metal. Each step increases headroom and treble extension while reducing magnetic memory. **Mix** uses a dry path aligned with the nominal transport delay. **Output** is final trim.

The 4× record stage uses Ren’s magnetic play operator and a bias-corrected saturation curve. This is a creative tape model with continuous speed control. It does not reproduce a calibrated tape formulation or a specific machine. The host receives the converter latency plus 2 ms of transport delay (160 samples total at 48 kHz).

## Tests

```sh
cmake -S projects/RenTape -B build/RenTape -DCMAKE_BUILD_TYPE=Release
cmake --build build/RenTape --target RenTape_VST3 RenTapeTests
ctest --test-dir build/RenTape -R RenTapeProcessor --output-on-failure
```
