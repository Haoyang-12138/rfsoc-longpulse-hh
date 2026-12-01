# Long arbitrary waveforms for QICK on RFSoC4x2

Precompiled RFSoC4x2 (XCZU48DR) firmware for long arbitrary waveform playback, with five DAC/readout configurations. Choose **one** ZIP from [`firmware/`](firmware/) for the configuration you need. Waveform durations below are the available arbitrary-waveform memory per DAC channel; they are not the duration of a complete experiment.

## Configurations

| ZIP | DAC A arbitrary waveform | DAC B arbitrary waveform | Readout / control |
| --- | ---: | ---: | --- |
| [`1dac100.zip`](firmware/1dac100.zip) | — | 100 µs | Single DAC; no ADC |
| [`feedback.zip`](firmware/feedback.zip) | 6.67 µs | 80 µs | One ADC, feedback, tProc v1 |
| [`2dac+2adc_timetagger.zip`](firmware/2dac%2B2adc_timetagger.zip) | 6.67 µs | 53.33 µs | Two time-tagging ADCs, tProc v2 |
| [`2dac80.zip`](firmware/2dac80.zip) | 80 µs | 80 µs | Two DACs; no ADC |
| [`2dac1adc.zip`](firmware/2dac1adc.zip) | 6.67 µs | 80 µs | One ADC, tProc v1 |

**DAC A and DAC B are physical output labels.** In the supplied 2DAC/1ADC notebook, generator channel `ch=0` is DAC B (the 80 µs output); check the loaded overlay's `soc['gens']` mapping before adapting code to another ZIP. The feedback and non-feedback 2DAC/1ADC configurations are different bitstreams.

## What is in each ZIP?

Every ZIP contains a precompiled FPGA `.bit` file and its matching hardware description `.hwh`. Some ZIPs also include a configuration-specific QICK Python library. The files currently in the repository are:

| ZIP | Bitstream | Hardware description | Additional files |
| --- | --- | --- | --- |
| `1dac100.zip` | `qick_4x2_arb100.bit` | `qick_4x2_arb100.hwh` | `qick_lib_arb100.zip` |
| `feedback.zip` | `qick_4x2_arb80_dac2_adc1_pa01.bit` | `qick_4x2_arb80_dac2_adc1_pa01.hwh` | `qick_lib_pa01.zip` |
| `2dac+2adc_timetagger.zip` | `2dac2adc.bit` | `qick_4x2_tt2.hwh` | qick_tt2_lib.zip|
| `2dac80.zip` | `qick_2dac80_b58.bit` | `qick_2dac80_b58.hwh` | `qick_r56_clockfix.zip` |
| `2dac1adc.zip` | `qick_4x2_arb80_dac2_adc1.bit` | `qick_4x2_arb80_dac2_adc1.hwh` | `qick_lib_dac2adc1.zip`, `RFSoC_2DAC1ADC_example.ipynb` |

**Example coverage:** [`RFSoC_2DAC1ADC_example.ipynb`](RFSoC_2DAC1ADC_example.ipynb) at the repository root is an identical copy of the notebook inside `2dac1adc.zip`. It targets that non-feedback 2DAC/1ADC configuration. The other four ZIPs currently contain no example notebook; adapt code and use the matching library where supplied.

**Time-tagger filename:** In `2dac+2adc_timetagger.zip`, the bitstream and HWH basenames differ. If your overlay loader looks for an HWH with the same basename as the bitstream, make a copy named `qick_4x2_tt2.bit` alongside `qick_4x2_tt2.hwh` before loading. This package does not include a patched QICK library or an example notebook.

## Quick start: 2DAC + 1ADC example

1. Connect to the RFSoC4x2's Jupyter server and download [`2dac1adc.zip`](firmware/2dac1adc.zip).
2. Extract its `out/` directory. Put the **contents** of `out/` together in one working directory on the board: `qick_4x2_arb80_dac2_adc1.bit`, `qick_4x2_arb80_dac2_adc1.hwh`, `qick_lib_dac2adc1.zip`, and `RFSoC_2DAC1ADC_example.ipynb`. Alternatively, upload the root-level copy of the notebook to that directory.
3. Open the notebook in that working directory with a fresh Python kernel and run the cells in order. The first cell extracts the bundled QICK library into `local_qick_scan/` and loads the bitstream. The waveform cell starts periodic output on DAC B (`ch=0`).
4. Run the final `stop_output()` cell to stop the generator. Check the RF output connection and attenuation before enabling output on your setup.

The notebook example constructs a 5 µs on / 5 µs off waveform with a 2–3 GHz chirp during the on interval. Its code uses `QickSoc(bitfile='qick_4x2_arb80_dac2_adc1.bit')`, imports the QICK package from `qick_lib_dac2adc1.zip`, and checks that the loaded overlay has tProc v1. Python executes on the RFSoC board. For configurations with a bundled QICK library, use that library with its matching bitstream rather than assuming the board's system-installed QICK package has the required waveform-memory support.

## Scope and attribution

This repository distributes precompiled firmware and the files listed above; FPGA build sources are not included. The custom QICK Python packages are provided alongside the bitstreams that use them. The 2DAC/1ADC package modifies the QICK generator driver's waveform-memory reporting using the custom `ENV_WORDS` parameter.

Based on [QICK](https://github.com/openquantumhardware/qick), upstream commit `bea61c157062c98d47f6dbb9a936a720e21fb49f` (as recorded for the original 2DAC/1ADC release). This is an independent extension. Retain the upstream copyright and MIT license notices when redistributing QICK code; third-party components remain subject to their own terms.
