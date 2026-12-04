# HP EliteBook 840 G6 (Comet Lake, 2 DMIC)

Layout 6. Verified on one machine, see "Verification" below.

| Item | Value |
| --- | --- |
| Machine | HP EliteBook 840 G6, i5-8365U (Comet Lake-U) |
| Audio controller | Intel Comet Lake H cAVS 1.8, PCI `8086:9dc8`, subsystem `103c:8549` |
| Codec | Realtek ALC215 (`0x10EC0215`), AppleALC layout-id 7 |
| Microphones | 2 PDM DMIC on the DSP (no analog internal mic on the codec) |
| macOS | 12.7.6 (OpenCore) |

## What differs from the other Comet Lake layouts (2 and 5)

1. **AppleHDA names the input engine `DevShortNameIn`, not `DevShortNameIMic`.** The codec graph
   has no wired internal microphone, only the two PDM mics on the DSP, so AppleHDA builds a single
   input engine whose data-source selector offers just `InternalMic`. The strict name match used to
   skip that engine, so the kext never took over and the microphone stayed silent.

   `isInternalMicEngine()` now also accepts `DevShortNameIn`, but only when **both**:

   - no engine named `DevShortNameIMic` exists anywhere on the machine, and
   - this engine's `IOAudioSelectorControl` really offers the `InternalMic` selection.

   Machines that do have a dedicated IMic engine keep the strict match, and a line-in-only engine is
   still rejected, so nothing changes for the existing layouts.

2. **No boot argument is needed.** This laptop's OpenCore setup writes `boot-args` into NVRAM but
   the variable does not always reach the kernel argument block (`nvram boot-args` shows
   `-sstdmiclayout=N` while `sysctl kern.bootargs` does not), so the driver used to log
   `no -sstdmiclayout argument - DSP disabled` and stay native. Layout 6 therefore lists
   `subsystems: ["103c:8549"]`; when the argument is absent the driver matches its own PCI
   subsystem id and selects the layout, and `LayoutAutoMatched` in ioreg says which path was taken.
   Hooks are registered unless `-sstdmicoff` or `-sstdmiclayout=0` explicitly asked otherwise.

3. **Layout values.** `sourceChannels` is 2 (one PDM controller, `IpcReplay2ch.hpp`), HDA stream
   id 6 / PCM tag 7 / pipeline 57 with 57 safety frames. `dsp.gain` is 200 (+6 dB): the measured
   noise floor is about -54 dBFS and normal speech about -20 dBFS, so +6 dB keeps roughly 8 dB of
   headroom at the loudest peaks. The system input slider does not affect this path — the samples
   come from the DSP, not from AppleHDA's converter.

## Install

`EFI/OC/Kexts/IntelSSTDMIC.kext` after Lilu. No boot argument required:

```
(no -sstdmiclayout needed; layout 6 is selected from subsystem 103c:8549)
```

`-sstdmiclayout=6` still forces it, and `-sstdmiclayout=0` keeps native HDA.

## Verification

Checked in ioreg (`ioreg -r -c IntelSSTDMIC -l`):

- `LayoutId = 6`, `LayoutAutoMatched = Yes`, `LayoutCount` unchanged (6)
- `EngineClass = CmlDspAudioEngine`, `DspActive = Yes`
- `HookRouteOk = 1`, `HookRouteEngine = 31` (all five lifecycle hooks installed) without recording
  anything first
- during recording `Streaming = Yes`, `SetupDone = Yes`, `HookFills` == `HookCalls`, `HookFrames`
  growing in step with the buffer size
- `LastError = OK FW_READY`

Measured from a recording of speech (`say`, then captured by the microphone): noise floor
-56.5 dBFS, speech -26.7 dBFS, SNR 29.8 dB, peak -8.4 dBFS, zero clipped samples, 16/24/32-bit and
44.1/48 kHz both fine. Sleep/wake: first recording after wake works.

## Notes

- Only 12.7.6 was tested here. Nothing in the driver is version specific, and the SOF firmware is
  embedded, so newer releases should work, but that is untested on this machine.

- The codec is ALC215, not ALC257. AppleALC layout-id 7 is what exposes the `InternalMic` selector
  here; without a working AppleALC layout the engine has no selector and the fallback match above
  will refuse the engine (by design).
- The 4-channel pipelines are not used: this machine has two microphones on one PDM controller, and
  the 4-channel IPC table has no `Dmic0` PGA anchors to write.
