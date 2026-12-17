# CLAUDE.md

`vcactl` is a frame-based closed-loop random vibration controller (NI DAQ + shaker).
README.md covers hardware wiring, usage, the control algorithm and the code layout; read it first.
This file only records what is not obvious from the code or README.

## Working in the repo

- Setup: `python -m venv .venv && .venv/bin/pip install -e ".[plot,test]"`, then `.venv/bin/pytest`.
  All tests use the simulated backend, so no hardware is needed.
- Windows venv: a venv can't be moved, because its launchers (`pip.exe`, `pytest.exe`,
  `vcactl.exe`) have its path built in. The checkout moved from
  `C:\Users\rkortmann\repos_WIN11\` to `C:\Users\rkortmann\win11_repos\`, so the old `.venv`
  failed with "Fatal error in launcher: Unable to create process using
  '...repos_WIN11...\python.exe'". Recreated 2026-12-07 (`deactivate`; delete `.venv`;
  `py -3.12 -m venv .venv`; `.\.venv\Scripts\Activate.ps1`; `python -m pip install -e
  ".[plot,test]"`); pytest passes in it. After moving the checkout again, recreate the venv the
  same way. Without a working venv, the tests also run with `$env:PYTHONPATH="src"; python -m
  pytest`.
- NI-DAQmx does not work under WSL2. In WSL2 always use `--sim`. OS per DAQ (NI's OS
  compatibility table, `DAQ/NI/NI Hardware and Software Operating
  System Compatibility Data.xlsx` in the Nextcloud folder, and the DT9837 manual): USB-6211 and
  USB-4431 Windows only; PXIe-4468 and the cDAQ-9174 with NI 9232/9234/9260/9263 Windows and
  Linux; DT9837A Linux only (UL for Linux, `uldaq`; Data Translation's Windows driver is not
  used). No single OS runs all of them. The tests, `check` and a `--sim` run passed with Windows
  Python 3.12 (2026-10-21). Install the Windows checkout editable (`pip install -e`):
  `DEFAULT_CONFIG_DIR` is found relative to the source tree.
- Check a profile without hardware:
  `vcactl check --shaker bk4809 --daq usb6211 --profile low_g`
- Work directly in the checked-out branch; no feature branch or PR is required.
- Don't commit or push. The user reviews and commits all changes themselves.
- Datasheets and manuals are not in the repo (the old `docs/` folder is gone); they are in the
  Nextcloud project folder (see "Documents outside the repo"), which is the second folder of the
  VS Code workspace `frame-based-vca-controller.code-workspace` (git-ignored on purpose; don't add
  it). Read PDFs with `pdftotext -layout`, or `pypdf` where poppler is not installed. Shaker and
  DAQ profile and sensor values must come from them. The `docs/...` paths in the config file comments are
  the old locations; the file names are unchanged.

## Shaker, DAQ, sensor + settings configs

Four files and a test profile combine into one run, each selected separately:

- Shaker (`--shaker`, `config/shakers/*.toml`): the exciter, its amplifier gain and the drive
  limits at the amplifier input (`max_drive_v`, `max_drive_rms_v`).
- DAQ (`--daq`, `config/daq/*.toml`, default `usb6211`): device settings plus `[limits]` with the
  data-sheet capabilities that settings are validated against (ranges, allowed rates, coupling,
  IEPE and its compliance voltage, driver, AO sync method, converter filters and delay). The
  settings file can override DAQ settings in a `[daq]` table, but never `model` or `[limits]`.
  `conditioner_gain` is the gain of an external IEPE conditioner (USB-6211). CompactDAQ files
  name the chassis in `device` and the modules in `ai_device`/`ao_device`.
- Sensor (`--sensor`, `config/sensors/*.toml`, default `pcb352b`): the control accelerometer's
  calibrated sensitivity, range, frequency range, mass and IEPE current range. Settings files
  may not have a `[sensor]` table (the loader rejects it).
- Settings (`--settings`, default key `default` = `config/settings/default.toml`; `--station` is
  an old alias): control tuning, pretest and the shaker-independent safety settings (payload,
  clipping, open-loop and overload aborts).
- Test profile (`--profile`, `config/test_profiles/*.toml`, e.g. `low_g`).
- Channels (`--channels`, `config/channels/*.toml`, optional): every AI channel of a run (see
  "Cantilever beam test support" below). Without it the run reads only `daq.ai_channel` with
  `--sensor`, exactly as before.

Every option takes a key (`<config-dir>/<kind>/<key>.toml`, via `resolve_config_path`) or a path.
`--shaker` and `--profile` are required on purpose: no silent default for the amplifier-dependent
drive limits or for the test itself.

Anything that depends on the amplifier belongs in the shaker file, so that no settings/shaker
combination can be wrong. `validate_setup` (called by the CLI and the `Controller`) checks the
cross-file rules: shaker `max_drive_v` <= `daq.ao_range_v` (the USB-4431 AO is only +/-3.5 V) and
`pretest.drive_rms_v` <= shaker `max_drive_rms_v`. `load_shaker` checks
`max_drive_rms_v` <= `max_drive_v` and <= `amp_input_full_v`. `validate_settings` checks a
DAQ IEPE current against the sensor's IEPE range, and the sensor's highest bias
(`iepe_bias_max_v`) plus its swing at `range_g_pk` against `limits.iepe_compliance_v` (352B:
16.0 V, 356B18: 17.2 V; DT9837A 18 V, NI 9234 19 V). The pre-flight check compares the band with
the sensor's frequency range and the acceleration peak (`safety.accel_crest_factor` x rms for
random) with `range_g_pk`; the runtime monitor aborts on a measured peak above it. The payload
in all checks and in the simulator is `safety.payload_kg` + sensor `mass_kg`
(`Settings.payload_total_kg`); the chain sensitivity is `Settings.v_per_g`.

### PCB 352B (default sensor, added 2026-10-23)

- Single axis, serial 526673; calibration from the user: 972 mV/g. Datasheet `352b_c.pdf` is a
  scan without a text layer (read it as an image).
- Default "for now" (user's choice) because its band is 2-10000 Hz against the 356B18's
  0.5-3000 Hz; same +/-5 g and ~1 V/g, so it is not the less sensitive sensor below. A more
  sensitive accelerometer may become the default later.
- `iepe_bias_max_v = 11.1` is the bias the user measured, not the datasheet's 8-14 V: with 14 V,
  14 + 4.86 V fails the DT9837A's 18 V compliance check. Re-measure it for another unit.

### PCB 356B18

- Serial LW266119; calibration from the user: x 980, y 1054, z 1048 mV/g. The z axis closes the
  loop (`sensitivity_mv_per_g = 1048`); the others are only in the file's comments.
- Intended for low-frequency, low-g tests: +/-5 g, 0.5-3000 Hz (+/-5 %). The shared
  `pretest.drive_rms_v` was lowered from 0.05 to 0.01 V for it: at 0.05 V the simulated pretest
  peaks above 5 g on the BK 4809 and BK 4801/4812. The higher-level example profiles
  (`flat`, `sloped`, `wideband`) fail its range check (and the 352B's); they wait for a
  less sensitive, higher-range accelerometer, which gets its own sensor file.
- Tests mostly use `tests/data/sensor_test.toml` (10 mV/g, +/-500 g, 1-10000 Hz) so that they are
  not limited by the PCB sensors.

### DAQ device notes

- USB-6211: SAR converters without anti-aliasing, so `decimation` >= 2 and AO is clocked from
  `ai/SampleClock`.
- USB-4431 and PXIe-4468 (DSA): delta-sigma with built-in anti-aliasing; AO runs on its own clock
  and starts on `ai/StartTrigger`; AO is hardware-timed only, so `force_zero` writes a short
  finite burst of zeros. Their converter filter delay (`limits.filter_delay_at(fs_io_hz)`) is
  added to the controller's drive/response alignment and is emulated by the simulator. For the
  PXIe-4468 it depends on the rate: `filter_delay_max_rate_hz`/`filter_delay_by_rate` hold the
  datasheet table, and `filter_delay_samples` applies above its last rate.
- Rates and frame size are chosen per run by `rates.resolve_rates` (called by the CLI before the
  backend is created; the controller and both backends refuse settings that are still "auto"):
  - I/O rate: the lowest of `daq.fs_io_auto_hz` (USB-4431: only 51.2 kS/s) whose band
    covers the profile's f_hi. Band (`config.daq_band_max_hz`, `Settings.f_band_max_hz`):
    `limits.passband_fraction` x `fs_io_hz` (0.5 USB-6211, 0.453 USB-4431, 0.454 PXIe-4468)
    and, with `decimation` > 1, 0.3 x control rate (the FIR passband).
  - Decimation: 1 on the DSA devices; on the USB-6211 the largest factor from 2 to 16
    (`MAX_DECIMATION`) with a whole-number control rate. The USB-6211 keeps fs_io >= 100 kS/s
    (no anti-aliasing filter; the 352B/356B18 resonances are >= 25/20 kHz).
  - Frame size: the smallest power of two with df <= `control.line_spacing_hz` (6.25 Hz) and
    <= f_lo / 2, so the loop timing in seconds (frames per level, pretest, averaging) stays as
    tuned at every rate. This choice (lowest rate; df kept near 6 Hz) is the user's.
  - Band mismatches (profile against the shaker, the sensor, the DAQ maximum and a fixed
    frame size) are one ConfigError. Highest test frequency with the DAQ as the only limit:
    USB-6211 37.5 kHz, USB-4431 23.2 kHz (43.5 kHz at 96 kS/s), PXIe-4468 90.8 kHz.
  - USB-4431 fixed at 51.2 kS/s (`fs_io_auto_hz = [51200]`, user's choice 2026-10-23): a change
    of AI rate or AO base rate makes the AO jump (datasheet "AO Transients"). The choice was
    made after a 10.5 V AI overload in the noise-floor blocks, first blamed on that transient;
    it was the IEPE start-up (next item), and no AO transient has been seen on the hardware.
    The fixed rate stays as a precaution. Tests that need the rate choice among all AO rates
    pass `fs_io_auto_hz = ()` (`test_rates.all_ao_rates`).
  - IEPE start-up (2026-10-26): switched on from cold, the 352B on the USB-4431 (AC coupling)
    reads 10.5 V for 0.1 s and settles in about 2.4 s; the excitation then stays on between
    DAQmx tasks. `NiDaq.start` therefore runs `_settle_iepe` (AI-only task, same channel, rate
    and range) until `wait_until_settled` sees the peak below 2 % of the range for 0.5 s
    (DaqFault after 30 s). The wait (`NiDaq.settle_s`) is printed after the run and saved as
    `iepe_settle_s` in meta.json (rewritten after the run). Not in the UL backend (DT9837A) yet. Verified: pretest after a
    power cycle passed (2026-10-26).
  - Decimation 1 (now the DSA default) has run only in the simulator. Tests that need exact
    numbers pin the old fixed rates with `conftest.pin_rates`.
- The simulator discretizes the shaker model with a bilinear transform at fs_io. At low DSA
  rates, resonances above about 0.4 fs_io are pushed below Nyquist (the TV 51110's 6.5 kHz
  lands at about 2.1 kHz at 5 kS/s), whereas a real DSA filters them out.
- AI range: `ai_range_v = "auto"` (default in all DAQ files) is resolved per run by
  `safety.select_ai_range` from the expected peak at `--level` (`expected_accel_peak_g` x
  `v_per_g`, + `ai_range_margin_db`). The controller passes it to `backend.start(prefill,
  ai_range_v)` and the `RuntimeMonitor`; `daq.ai_range_v` itself may still be "auto". One range
  per run, so the pretest probes at -20 dB and lowers its drive to stay within half the range.
- The DSA profiles are untested on hardware, except the USB-4431 loopback (serial 1DFD63D,
  NI-DAQmx 26.5.0, 2026-10-23): start-trigger sync gives 0 ppm drift and flat gain. Its
  measured delay replaced the datasheet sum (39 + 63.3 = 102, off by 40 samples at 96 kS/s):
  the ADC adds 39 samples at every rate (DAQmx `ai_remove_filter_delay` is False), the DAC
  23-64 samples depending on the AO divider n. The PXIe-4468 comment says its driver
  compensates the AI delay; unverified. Coupling, IEPE and control runs are still untested.
  A second USB-4431 (serial 1936B61, 2026-10-28) gave the same delay at all 20 rates within
  0.01 samples (`runs/20261028-usb4431_1936B61_delay_sweep`) and the same results in every
  hardware test (random, sweeps, open loop, stepped sine, ring-down, IEPE start-up 2.40 s).
  Both were named Dev1 in NI MAX. A sensor that has been unplugged settles slower at its first
  IEPE start-up (3.3 s, undershoot -3.6 V at 1.6 s); repeat the capture for a fair comparison.
- Decimation 1 needs both an AI anti-aliasing and an AO reconstruction filter
  (`limits.antialias_filter`, `ao_reconstruction_filter`); otherwise the FIR interpolates the
  drive (USB-6211, NI 9263).
- cDAQ-9174 (`cdaq9234_9260`, `cdaq9232_9263`, added 2026-10-21, simulator only):
  - NI 9234 + NI 9260: separate delta-sigma modules with their own 13.1072 MHz oscillators.
    DAQmx shares timebase/sync pulse/start trigger automatically only within one task (and AI
    and AO cannot share a task), so `ao_sync = "shared_timebase"` gives the AO task the AI
    task's `samp_clk_timebase_term` and the AI start trigger. nidaqmx 1.6 has no sync-pulse
    source property; the start trigger should do. Whether DAQmx accepts this route on the
    cDAQ-9174 is the main open point: check with `vcactl loopback` (drift must be 0 ppm, delay
    about 71 samples). Fallback: the 9232/9263 pair.
  - NI 9232 + NI 9263: AO clocked from `ai/SampleClock` (NI: the non-delta-sigma module takes the
    delta-sigma clock). The NI 9263 has no reconstruction filter, so decimation >= 2 and fs_io >=
    51.2 kS/s. NI-DAQmx picks the highest decimation for the NI 9232/9234, so its input delay is
    29/fs at 51.2 kS/s and 30/fs at 102.4 kS/s (+ about one sample for the AO).
  - Delta-sigma modules (NI 9260) do not support on-demand AO: `force_zero` writes a burst.
- DT9837A (`dt9837a`, `src/vcactl/daq/ul.py`, added 2026-10-21, tested only against a fake
  uldaq in `tests/test_ul_backend.py`):
  - **Start alignment:** uldaq has no simultaneous AI/AO start. The backend starts AI, then AO
    with a 10 mV chirp marker, finds it in the `DAQI_DAC` readback (an analog measurement of the
    AO output) and cuts the AI stream so that returned sample n belongs to AO sample n at the
    output. `filter_delay_samples` is therefore 0.
  - **AO lag:** in continuous mode uldaq keeps the 8192-sample AO FIFO and 32 USB transfers of
    10 ms full (src/usb/UsbScanTransferOut.cpp, AoUsb9837x.h). So the AO runs about 0.48 s
    behind the written data at 51.2 kS/s. `limits.ao_fifo_samples`/`ao_transfer_s` model this;
    `resolve_rates` raises `ao_queue_blocks` to cover it, and `start` checks the measured lag.
    The user chose a 51.2 kS/s floor for it (lag 0.5 s, 1.2 s at 10 kS/s).
  - **Consequences:** about 0.6 s of drive plays after an abort. The sine gain is scaled by
    4 / (queue + 2). In the sim, sweeps through resonances track less tightly (85 % within
    1 dB at 6 oct/min, 96 % at 3 oct/min).
  - **Rates:** the AI and AO PLLs are identical up to 52.734 kS/s (above it the AI uses 256 x fs),
    so `fs_max_hz = 52734`; `start` refuses differing actual rates.
  - **AO filter:** the 2-pole 10 kHz Butterworth AO filter is compensated by the loop; the band
    goes to 0.453 fs = 23.9 kHz (user's choice, option 2). The drive limits apply before the
    filter, so above 10 kHz less drive reaches the amplifier.
  - **Watchdog:** a continuous UL scan would replay old drive. A watchdog thread zeroes taken AO
    samples and stops the AO at 0 V if writes stop for `STALL_S`.
- `vcactl loopback` (`src/vcactl/loopback.py`): AO wired to a spare AI channel, amplifier
  disconnected; noise at the highest auto rate; reports the delay (start/end), the drift (ppm)
  and the gain against `filter_delay_samples`. The backends take an optional
  `loopback_channel` (second AI channel, IEPE off, DC), and `read` then returns two columns.

### Payload limits (all shaker files)

- `payload_static_max_kg`: the payload whose weight uses up the half-stroke when mounted vertically
  (stiffness * half-stroke / g). Derived for the TIRA shakers and the BK 4809 (their datasheets
  give no static limit); from the 4801 manual (133 N on the flexures) for the 4801/4812. The
  pre-flight check compares `safety.payload_kg` against it.
- The dynamic payload limit is not a separate setting: it is the force check
  ((moving mass + payload) * a_rms <= `force_random_rms_n`). Each shaker file has a comment
  table of payload limits for flat profiles from 20 Hz to f_max (columns: 0.001/0.01/0.05 g2/Hz,
  labelled by the 3 sigma peak-peak stroke they need), also capped by stroke for vertical mounting
  (sag + half the vibration stroke <= half-stroke). Regenerate the tables when the force rating,
  moving mass, stiffness or stroke changes, and rebuild `Shakers/shaker_comparison.pdf` in the
  Nextcloud folder with `tools/shaker_comparison.py --out ...` (same calculation;
  amplifier/cooling/mass facts that are not in the shaker files are in its `EXTRA` table).
- Static sag is not subtracted from the usable displacement in the pre-flight check.

### TIRA TV 51110 / TV 52110 + BDA 120

- The BDA 120 has voltage mode only (datasheet: "Voltage-/Current mode yes/no"). Full power is
  reached at 3.5 V peak (1 kHz sine) input, so `amp_input_full_v = 2.47` V rms.
- `[sim] amp_gain_a_per_v = 2.23` is the mid-band equivalent (5.5 A rms at 2.47 V rms) for the
  simulator's current-drive model; back-EMF damping in voltage mode is not modelled.

### BK 4809 + DAP-Audio Palladium P-2000 assumptions (not stated in the datasheets)

- The 4809 is driven by a Palladium P-2000 (an audio amplifier), no longer by the BK 2718. The
  source is the Palladium Vintage series product manual (P-400 to P-2000; use the P-2000 column).
- The P-2000 is a voltage amplifier without a current limit: 91x standard gain with the attenuator
  fully clockwise, 750 W/8 ohm or 1025 W/4 ohm per channel. The drive limits in the shaker file are
  the only protection of the 4809's 5 A rms coil rating. Use stereo mode, one channel, never
  bridged; the ~2 ohm coil is below the 4 ohm rated load, but needs only ~10 V rms / 50 W.
- Amplifier setup (the user's choice): the channel attenuator turned down to about -20 dB; the
  user measured the gain as 9 V/V (function generator, true-RMS multimeter; 2026-10-27). Into
  the ~2 ohm coil this gives ~4.5 A/V, so the 5 A rms rating is reached at 1.11 V rms input
  (`amp_input_full_v = 1.11`, `[sim] amp_gain_a_per_v = 4.5`, a mid-band equivalent; back-EMF
  damping in voltage mode is not modelled). The knob is uncalibrated: after turning it, measure
  the gain G again; then `amp_input_full_v = 10 / G`, both drive limits scale by the same
  factor, and `[sim] amp_gain_a_per_v = G / 2`. Update them together.
  With the attenuator fully clockwise the full rating would be at 0.11 V rms, and the shared
  `pretest.drive_rms_v = 0.01` would already drive ~9 % of the rating.
- Drive limits: `max_drive_v = 2.7` (peak clip, about 3 sigma of the rms limit) and
  `max_drive_rms_v = 0.89` (80 % of the 1.11 V rms rating).
- `f_min_hz = 20`: the P-2000 is specified 20 Hz - 20 kHz (+0.1/-3 dB), with a subsonic
  protection circuit at 10 Hz and a high-frequency protection that disconnects the output on
  excessive HF energy (threshold not given; untested with wideband random drive).
- The datasheets give no random-vibration rating. `force_random_rms_n = 31.5` and
  `accel_random_rms_g = 53` are derived as the 44.5 N sine peak / sqrt(2), and 31.5 N / 0.060 kg.
  Replace them if a real rating becomes available.
- Rated without forced air cooling (44.5 N, 75 g). With cooling the datasheet allows 60 N and
  about 100 g; the profile does not use those.

### BK 4801/4812 + 2707 assumptions (not stated in the manuals)

- The sources are old instruction manuals (scanned with a text layer), not datasheets; the 4812
  values are in the 4801 manual, section 9.3.2.
- The lab's head (photo of its plate, 2026-12-16: Nextcloud `Shakers/BK4812_data.jpg`): Type
  4812, serial 574230, TH Delft inventory 021.76.0003 (Toegepaste Mechanica). Plate: current
  limit 22 A rms (the manual says 23 A rms with cooling; the plate wins), displacement 12.7 mm,
  head constant 2.3 in/(V s) (= 58 mm/(V s), as in the manual), bolt torque 0.35 kgm (3.4 N m).
- Amplifier setup: OUTPUT IMPEDANCE "High" (current mode, 14 A/V), AMPLIFIER GAIN fully clockwise,
  CURRENT LIMIT at or below the 22 A rms on the head's plate. Full output (22 A rms) is reached at
  1.57 V rms input (`amp_input_full_v`). Current mode was chosen because the simulator models a
  current-driven shaker; in "Low" (voltage) mode the 2707 is 5 V/V and the response depends on the
  coil impedance and back-EMF, so `amp_input_full_v` and `[sim]` would need revisiting.
- Drive limits: `max_drive_v = 3.5` (fits the USB-4431 +/-3.5 V AO range) and
  `max_drive_rms_v = 1.25` (80 % of 1.57 V rms).
- Random ratings derived like the BK 4809: 445 N sine peak / sqrt(2) = 315 N rms, 100 g / sqrt(2)
  = 70 g rms. `bl_n_per_a = 17.2` is 1 / head constant (58 mm/Vs).
- `f_min_hz = 5`: the 2707 gives full current only from 40 Hz (11 A at and below 5 Hz).
  `f_max_hz = 10000`: the 2707 full-output limit; the head resonance is at 7.2 kHz.
- First hardware tests run 2026-12-16/17 (all steps done; results below): test instruction in the Nextcloud
  `Shaker tests/2026-12 BK 4801 first tests/`. The 4809 set (same profiles and levels) plus
  `sine_sweep_lf` (5-200 Hz; see below), `ringdown_lf` (now 60 Hz, the measured suspension resonance
  on ~0.5 kg) and a voltage-mode comparison. Every step ran in the sim without an abort.
  User's choices: CURRENT LIMIT on the 2707 at 3 A rms for these tests (set by the user
  2026-12-16, halfway between the knob's 2 and 4 A marks; the low-frequency sweep needs ~1.2 A
  peak of flexure force); no random profile above 3 kHz. Whether the manual's section 3.6 link
  ("very high output impedance", oscillation in "Low") is fitted is unknown: the instruction
  checks for oscillation at switch-on in voltage mode and skips that part if it shows.
  Preparation done by the user 2026-12-16: bolt and sensor checked, coil resistance measured,
  USB-4431 connected and seen by the PC; the card is serial 1DFD63D (the October 4809 card,
  photo in the Nextcloud `DAQ/NI/NI-USB-4431-ID-sticker.jpg`).
  2707 rear panel (photo `Shakers/Amplifiers/BK2707-back.jpg`, 2026-12-16; serial 581258,
  inventory 021.76.0005, 1316 h): the EXCITER INTERLOCK switch sits under a screwed protective
  cover (the user removed it 2026-12-16; found at "Bypass"), and the ACCESSORY socket has no
  plug. Set to "In", the EXCITER lamp lit and blocked the input with the blower running, so the
  exciter protection loop is open (likely the factory link pins 1-2 of the ACCESSORY socket is
  missing). The instruction keeps "Bypass" and checks the blower by hand before every
  "Load On". To restore the protection: a WK-6-32C plug with pins 1-2 linked (technician).
  2707 gain in current mode measured by the user 2026-12-16 (function generator 30 mV rms, CURRENT
  MONITOR 8 mV rms = 0.40 A rms, same at 1 kHz and 100 Hz): G = 13.3 A/V, 5 % below the file's
  14 A/V; file kept (errs on the safe side).
  Background (2026-12-16, runs 20261216-104931/-105023/-105131/-113319_record): amplifier off
  0.5 mg rms; Power On (field, coil open) 22 mg, nearly all the 100 Hz field ripple (2707 manual
  3.7); Load On 43 mg: plus 22 mg at 50 Hz, 7-9 mg at 150/250/450 Hz and a 3.65-3.85 kHz cluster.
  With the gain at Reset (input blocked) the 50 Hz hum stays (27 mg), so it is the 2707's own
  (~65 dB below full output vs >= 75 dB spec; likely aged supply capacitors), not a ground loop.
  An earlier set of recordings (all at Load On by mistake) was deleted. Accepted for the tests:
  alarms expected at the 50/100 Hz lines at -12/-6 dB random and near 50/100 Hz in low-level sine.
  Pretests (2026-12-16, runs 20261216-113909 low_g and -114100 low_g_10k; the sensor-range cap
  lowered the drive to 7.4 and 2.4 mV rms): mass line 53-56 g/V at 0.5-1 kHz (47 expected from
  G = 13.3; moving mass ~0.43 kg, later 0.45-0.5 kg from the 47 g/V mass line); suspension resonance ~60 Hz (peak 156 g/V at 62.5 Hz), so
  ~65 N/mm, not the manual's 21 N/mm (the 4809 also showed ~5x its datasheet stiffness);
  `ringdown_lf` moved from 33 to 60 Hz (user). The 352B magnet on the M5 bolt resonates at
  3.7 kHz (+28 dB) and over-reads ~3 dB at 2 kHz, 8-9 dB at 3 kHz: user chose to improve the
  mount (stud, or wax/grease on a flat steel disc) and repeat the 10 kHz pretest before the
  random runs. With 65 N/mm, `sine_sweep_lf` needs ~65 N (2.7 A rms) at 5 Hz.
  Mount attempts (10 kHz pretests 2026-12-16/17): wax on the bolt head 3.6 kHz; a shorter M5
  screw 2.7 kHz; plus a flat steel disc under the magnet: no change; screw tightened (<= 3.4 N m)
  3.5 kHz, over-read ~0.5 dB at 1 kHz, 1.5 dB at 1.5 kHz, 4 dB at 2 kHz. The weak spot is the
  screw-insert joint; the ~8 kHz head resonance never moved. User's decision (2026-12-17):
  random and sine sweep tests stop at 1 kHz with new profiles `low_g_1k` (low_g's PSD, 20-1000
  Hz, 0.31 g rms) and `sine_sweep_1k` (20-1000 Hz, 0.5 g); a stud mount later.
  First random run at -12 dB (run 20261217-094912) aborted at once: the ramp starts 12 dB below
  the target (20 mg rms), under the ~40 mg rms of hum in 20-1000 Hz, so the rms error was +6.3 dB.
  User's choice: `config/settings/no_ramp.toml` (default.toml with start_level_db = 0) for the
  -12 and -6 dB runs; 0 dB keeps the ramp. Keep no_ramp.toml equal to default.toml otherwise.
  Possible later vcactl change: start the ramp a few dB above the pretest's noise floor.
  Random results (runs 20261217-095410/-095516/-095629): -12 dB +0.57 dB rms (50/100 Hz lines
  +10.5/+8.2 dB, correction at its 15 dB limit), -6 dB +0.03 dB, 0 dB +0.15 dB with all lines
  within 1.5 dB (std 0.7 dB; 4809 Oct: +1.2 %, 0.65 dB). Sine sweeps (sine_sweep_1k): -12 dB
  aborted at 50 Hz (100044; hum beat +4.1/-3.3 dB, vcactl chases the beat; user: accept as a
  finding, no rerun); 0 dB max 1.3 dB at 51 Hz, else within 0.4 dB (100639, 102438 recorded);
  open loop at 1 kHz 0.062-1.58 g (101812, recorded).
  `sine_sweep_lf` changed 2026-12-17 (user): 1 mm p-p from 5 Hz to the 15.76 Hz crossover, then
  0.5 g to 200 Hz (was 0.1 g, which would abort on the 50 Hz hum); full level only, ~1.35 A rms
  below 16 Hz with the measured ~65 N/mm.
  Run 20261217-103620: passed, within 0.5 dB except 1.2 dB at 51 Hz (hum); 5-16 Hz drive
  ~110-120 mV pk = 1.13 A rms, i.e. ~27 N for 0.5 mm -> ~55 N/mm (consistent with the resonance).
  Stepped sine (20261217-104237, recorded): 63 steps passed; step means within 0.1 dB (worst at
  100 Hz), single dwell checks up to 1.35/0.70/0.36 dB at 56 Hz (hum beat, halves per level);
  the exact-50 Hz step holds (coherent with the hum). |H| linear within 0.5 dB except at 50/100 Hz,
  where the hum/ripple bias the estimate.
  Ring-downs (20261217-104850 at 120 Hz, -105001 at 60 Hz): after subtracting the hum (fitted
  50 Hz harmonics in t > 0.4 s), free decay at ~55.5 Hz undamped, sigma 44-48 1/s, zeta 0.13-0.14
  at all levels and both drive frequencies; 10 %/5 % after ~50/65 ms (4809: 3 ms). Current mode
  leaves the coil open, so c ~ 2 sigma m ~ 40 N s/m is the shaker's own damping (m ~0.43 kg);
  k ~ 53 N/mm (with m 0.45-0.5 kg from the 47 g/V mass line: 55-60 N/mm, c 40-45 N s/m).
  Voltage mode (2026-12-17; gain 5.0 V/V, |Z| 0.7 ohm at 1 kHz, 1.25 ohm at 100 Hz = back-EMF):
  background 31 mg rms, 50 Hz hum gone (1.5 mg) but 100 Hz ripple 30 mg (21 in current mode);
  pretest has no suspension resonance (3.5 g/V at 20 Hz, 27 g/V at 1 kHz); sine_sweep_1k max
  0.98 dB at 101 Hz, +/-0.07 dB at 50 Hz; ring-downs without swinging. In the October band (20-1000 Hz) voltage mode at 0 dB is below 10 % after
  4.4/6.2 ms (120/60 Hz), current mode after 43/56 ms. A slower 2-20 Hz decay shows in both modes
  (measurement chain's AC coupling or real creep; open). Runs 20261217-110558 ... -111412.
  Report (2026-12-17): Nextcloud `Shaker tests/2026-12 BK 4801 first tests/shaker_tests_2026-12-17.md`
  + PDF (md2pdf.py) + `figures/`, made with `tools/report_figures.py` (options below). Only vcactl, shaker and amplifier; no cantilever content (user).
  `mode_label` writes "current drive" / "voltage drive" (user, 2026-12-17: "mode" means a
  vibration mode to the report's reader); the background legend sits below the plot.
- `tools/report_figures.py` additions (2026-12-17): `--background RUN=LABEL ...` (record spectra),
  `--mounts RUN=LABEL ...` (over-reading per mount), `--modes-frf A B [--modes-sine C D]`,
  `--ringdown-modes` (pairs per row), `--remove-hum` (`remove_hum`: fitted 50 Hz harmonic series
  from t > 0.4 s, subtracted), `--ringdown-ms`, `--ref-band LO HI` (mass-line band for the
  over-reading; 400 700 for the 4801 mount). Axes adapt to large errors; labels name the drive
  type (current/voltage drive) when a sweep figure mixes them. The 4801 report figures: `--band-hi 1000 --ref-band 400 700`,
  `--frf` = run 20261217-085743, `--ringdown-modes` = -104850 -111325 -105001 -111412 with
  `--remove-hum --ringdown-ms 120`.
- Sensor mount (user, 2026-12-16): the 4812 table is anodised aluminium, so the 352B stands
  with its magnet on a steel disc clamped by a short M5 screw in the table insert (no stud). The
  screw-insert joint resonates at 2.7-3.7 kHz, so 4801 profiles stop at 1 kHz until a stud mount
  is fitted (see the mount attempts above).
- `bk4801_4812_vmode.toml` (2026-12-16, sim only): the 2707 in "Low" (voltage) mode, 5 V/V.
  Coil + cable measured by the user 2026-12-16 (two-wire, pins 1-2 of the AMPLIFIER OUTPUT
  plug): 0.3-0.4 ohm minus 0.1-0.2 ohm probes = 0.1-0.3 ohm, ~0.2 ohm (first guess was 0.45 ohm
  from "220 VA into 0.5 ohm"). Drive limits use R = 0.1 ohm: `amp_input_full_v = min(10, 22 R)
  / G` = 0.44 V rms, `max_drive_rms_v` 0.35, `max_drive_v` 1.0; `[sim] amp_gain_a_per_v` 25
  (5 / 0.2). The voltage-mode gain check in the instruction uses 10 mV rms. Update from a
  four-wire R or |Z| at 100 Hz. Never use one mode's file with the other mode. Prediction for
  the hardware: the shorted coil gives (Bl)^2/R ~ 1500 N s/m (1000-3000) against ~205 N s/m
  critical damping of the suspension, so no 33 Hz peak and an overdamped ring-down in voltage
  mode (back-EMF is not in the simulator).
- In the sim, the flat `low_g_10k` pretest (10 mV rms) reached 5.7 g on the 4812's 7.2 kHz
  head resonance (Q 8) and aborted on the 352B's range. Fixed 2026-12-16:
  `_pretest_drive_rms` now caps the probe at half the control sensor's range as well as half
  the AI range (test `test_pretest_drive_kept_within_sensor_range`); the drive drops to ~4.5 mV.
- Residual motion: the manuals disagree. 4801 manual section 3.13 says "0,05 mms^-2" (read
  literally 0.05 mm/s^2, ~5 ug); the 2707 manual section 3.7 says "70 dB below full force"
  (~30 mg on the bare table, mostly 100 Hz field ripple). The 4809 showed 1 mg rms. Measured
  2026-12-16: the 2707 manual is closer (22 mg field ripple, plus 22 mg 50 Hz hum in current
  mode; see "Background" above).

## Documents outside the repo

- Project folder (Nextcloud, synced; anything written there is shared):
  `D:\nextcloud\CITG-macrolab\Projecten\CSAA04 EPICA DP (HF Shakers Alessandro)`,
  in WSL `/mnt/d/nextcloud/CITG-macrolab/Projecten/CSAA04 EPICA DP (HF Shakers Alessandro)`.
  It holds the datasheets and manuals the config files come from, the design documents and the
  presentation for the researcher.
- Which notes go where: notes about the code in this repo (including its config files, tools,
  tests and hardware results) go in this file; all other notes (the project folder's layout,
  the design documents in `docs_and_feedback/`, the presentation, lab facts and people) go in
  `CLAUDE.md` in the project folder root (the second workspace folder). Read that file before
  working on anything in the project folder.
- `tools/shaker_comparison.py` is imported by `client_options_deck.py` in the project folder
  (next to the deck; it finds the repo through `VCACTL_REPO`): keep `EXTRA`, `KEYS` and
  `payload_limit` importable.
- Code consequences of proposals v2/v3, not built yet: importing the measuring device's data
  (v3 is device-neutral: the Q2's HDF5, the Railway group's PSV-400-3D export, or an in-house
  laser line on a cDAQ-9174 with NI 9220 + NI 9234; Appendix E item 8, see "Still to do" under
  "Cantilever beam test support"); a "magnet allowed" static digital output on the USB-6211
  for the electromagnet's controller (item 9; less critical since 2026-12-03, when the
  researchers chose passive electromagnetic damping for now, with no active control); a multi-sine drive with 2–4 user-set sine
  components (item 10). Also wanted (v3 issue 6): a force limit per test, about 1.5× the
  expected force. `safety.force_limit_n` is per settings file today, so a per-profile override
  would be a small change.

## Status

- Sine sweep (`src/vcactl/sine.py`) ran on the BK 4809 setup (2026-10-26, `sine_sweep` at
  -12 dB and 0 dB: 20-2000 Hz in 6.6 min, all 4983 steps within +/-0.1 dB, through the
  150 Hz resonance within 0.04 dB; at 0 dB 0.5 g with at most 69 mV peak drive). The largest
  error (+0.07-0.09 dB, 20-25 Hz, at every level) is because the pretest band starts at the
  shaker's `f_min_hz` (20 Hz), so its lowest line is 25 Hz and `_h_at` holds |H(25 Hz)| below it;
  only `corr_db` follows the rising |H| there, and it trails the sweep. Stepped sine
  too (2026-10-27, `stepped_sine`, 63 steps): dwell means within 0.002 dB, every step settled
  in the 2 s minimum, |H| equal at the three levels within 0.2 dB. The jump from the last
  step of a level (500 Hz) to the first of the next (50 Hz) glided in one half-frame with the
  drive amplitude interpolated linearly, so it overshot near the 150 Hz resonance (0.41 g for
  0.25 g, 0.79 g for 0.5 g, ~50 ms, before the dwell); 1/6-octave steps did not. Fixed
  2026-10-27: a step > `JUMP_FADE_OCT` (0.5 oct) runs `_fade_out` (0.5 s) and `_ramp_in`
  from silence (sim: peak 0.50 g for 0.5 g; without the fade 1.05 V on the auto 1 V range,
  an AI-overload abort). Confirmed on the hardware (2026-10-27): peak between levels equals
  the dwell peak (0.293 vs 0.294 g, 0.540 vs 0.547 g, noise included). Ring-down
  too (2026-10-27, `ringdown`, 120 Hz, three levels): the bare 4809 stops within 3 ms (below
  10 %), the same at every level. Re-analysed 2026-12-07 (damped-sinusoid fit to the
  ringdown_L*F1.csv of `20261027-125139` and `20261028-090206`): sigma ~600 1/s, ~130 Hz
  undamped, zeta ~0.7. The P-2000 holding 0 V shorts the coil, but that back-EMF braking is
  only ~1/6 of it: the mass line (29 g/V) and G = 9 V/V give Bl/(R m) ~ 31.7, so the coil's
  decay rate Bl^2/(2 R m) ~ 100 1/s (it alone would take ~23 ms to 10 %). The rest is the
  shaker's own damping (flexures and/or eddy currents), present with any amplifier; total
  c = 2 m sigma ~ 100-125 N s/m for m = 85-105 g. The free frequency implies ~55-70 N/mm, not
  the datasheet's 12 N/mm (unexplained). The first attempt underflowed the AO (-200621): `RunLogger.timeseries` formatted
  the 2 s ring-down CSV (0.15 s) during the stream; it now queues it and writes on `close()`.
  Writing anything slow during the stream is unsafe: the AO queue lasts 2 half-frames (160 ms
  at 51.2 kS/s). They control the base (one AI channel); response-controlled and phase-resonant sine (as in
  the TRC joint-damping tests) need a second AI channel and are deferred.

- Report support (2026-10-27): `--record` (raw.f32 via `RunLogger.raw`, recorded in
  `ControllerBase._io` at the control rate) and `--open-loop HZ` (`SineController`
  `open_loop_cal_hz`: constant drive from |H(HZ)|, no correction, no tolerance abort or settle;
  the open-loop check compares with the expected uncorrected response). Comparison only, sine
  sweeps only. `tools/report_figures.py` and `tools/iepe_startup.py` make the report figures;
  the report is the Nextcloud `Shaker tests/2026-10 BK 4809 first tests/shaker_tests_2026-10-26.md`
  (figures in `figures/` beside it).
  Hardware comparison (2026-10-27, `sine_sweep` 0 dB, magnet mount): open loop at 1 kHz
  (17.1 mV) gave 0.11 g at 20 Hz to 0.85 g at 150 Hz, 46 % of the sweep beyond 3 dB; closed
  loop 0.498-0.505 g. The 4809's low resonance peaks at 150 Hz (broad, 100-300 Hz).

- The laser displacement sensor as control sensor (commit dfadd62) was dropped on 2026-10-14 and
  its code and config removed; the loop is always closed with the accelerometer.
- BK 4809 + P-2000 + USB-4431 + 352B: `pretest` at -12 dB passed on the hardware (2026-10-23:
  0.30 g rms at 0.01 V rms, coherence 1.000, SNR 47 dB, noise floor mostly the amplifier).
  First `run` on hardware: `low_g` at -12 dB for 30 s (2026-10-26): -0.03 dB rms error, line
  errors 0.49 dB std (max +/-1.8 dB, no alarms), coherence >= 0.967. Measured H is 28-31 g/V
  above 1 kHz, matching the mass line of the shaker file (4.5 A/V x 6.4 N/A / 0.105 kg); it
  peaks near 150 Hz and is 8 g/V at 20 Hz (voltage drive, not in the simulator). Also passed
  at -6 dB (30 s) and 0 dB (60 s: +0.10 dB, line std 0.65 dB, no alarms, peak 2.62 g, drive
  0.019 V rms, no clipping). Stepped sine and ring-down followed on 2026-10-27, and the BK
  4801/4812 + 2707 set on 2026-12-16/17 (see its section). Higher levels (they need a
  wider-range sensor) are untested on hardware.
- The 352B is on a magnet mount (no stud available, user's choice to stay at 3 kHz,
  2026-10-26). A `low_g_10k` pretest showed a mounting resonance at 6.6 kHz (+20 dB, Q 12;
  the 4809 bare table resonates at 20 kHz). Over-reading against the 1-2 kHz level: 0.6 dB at
  3 kHz, 1.3 at 3.5, 2.4 at 4, 4.8 at 5 kHz, so the controller under-tests the table by that
  much. Keep profiles <= 3 kHz (at most 4 kHz) until the sensor is stud- or wax-mounted.

### Cantilever beam test support (2026-11-12, simulator only)

Built for the researcher's cantilever damping tests (`docs_and_feedback/cantilever_test_proposal.md`
in the Nextcloud folder; its section 6 lists the seven additions, all done). Everything runs in the
simulator and against fake drivers (`tests/test_channels.py` has a fake nidaqmx); nothing is
tested on hardware yet. User's choices: all seven in milestones; channel sets in a new
`--channels` file per test.

- **Channels (`config.py`).** `Settings.extra_channels` (`AiChannel`), `has_control`,
  `control_name`, `aux`. The control channel stays in `daq.ai_channel` + `settings.sensor`
  (`Settings.control_channel`); a channels file's `role = "control"` entry rewrites those, and
  `--sensor` given as well is an error (`load_channels(..., sensor_given=)`; `--sensor` now
  defaults to None, meaning pcb352b). `Settings.channels` = control first, then extras.
  `SensorConfig` has `unit` g or N (`sensitivity_mv_per_n`, `range_n_pk`); f_min/f_max may be 0
  for recorded-only sensors (the B&K data sheets give none), not for the control sensor.
  `limits.ai_channels_max` (all six DAQ files, from the spec sheets) and
  `limits.ai_aggregate_rate_hz` (USB-6211 250 kS/s). Extra channels' `range_v = "auto"`: the
  smallest range for the sensor's full range (`auto_range_v`).
- **Backends.** `read_channels(settings, loopback_channel)` (daq/base.py) is the column order;
  `read` returns (n,) for one channel, else (n, k). `start(None, range)` = input only (no AO
  task; NiDaq, UlDaq, sim). `_settle_iepe` settles every IEPE channel (normalised per range).
  `SimulatedDaq` columns by role: response = `RESPONSE_FRACTION` (2 %) of the table
  acceleration, force = `safety.payload_kg` x a x g, hammer = noise (or `TapSim` pulses).
- **Controller.** `_io` decimates the extra columns with a second (2-D) `Decimator` (same
  taps, same delay), keeps them in `extra_hist`, records them in raw.f32 and the ring-down CSVs.
  `StepResult.ai_peaks_v` (all channels) goes to `RuntimeMonitor.check_io`, which takes a scalar
  or an array; `safety.check_channel` checks overload, sensor range and `safety.force_limit_n`.
  `ControllerBase.response_lag` = P x half + delay (in meta `raw.response_lag_samples`).
- **record / tap.** `record.py` (`InputStream`, `run_record`), `tap.py` (`TapTest`, tap
  profiles `type = "tap"`, rejected by `load_profile`). Both at the lowest auto rate,
  decimation 1. An overloaded tap rejects the hit instead of aborting. `--confirm` asks in a
  thread while the stream keeps being read.
- **Periodic random (`drive = "periodic"`).** Ramp with random drive; at RUN the controller
  switches to `PeriodicDriveGenerator` (crossfade with the random generator's tail). Corrections
  once per period from `resp_period` (linear average over the period, dof 2 x frames) with
  `periodic_correction_gain` 0.5 and `periodic_deadband_db` 1.0; `_drive_psd` is recomputed only
  when a correction applies (recomputing every block from the ever-updating FRF changed every
  period). events.csv: `period_start` (raw_sample, change_db) and `rampdown`.
- **Aux DAQ (`[aux]` in a channels file, daq/aux_daq.py, analysis/sync.py).** USB-6211 AI task
  exports its start trigger (PFI 4) to the USB-4431's AI start trigger (PFI 0); the 4431 AI is
  armed first, then the 6211 starts. ao.f32 (AO samples incl. prefill) + aux.f32 via
  `backend.sink` (= `RunLogger.raw_block`). Input-only runs with aux play 10 mV chirp markers
  every 2 s (`MARKER_EVERY_S`). Alignment: AO index n = a + rate x tau (aux time); coarse
  offset from the first 1.5 s only (drift smears longer spans; repeated markers alias), then a
  tracking pass and a fixed-line pass with +/-64-sample windows. Rows of aux_aligned.f32 = AI
  samples (AO index + `filter_delay_at`, the controller's own model), so they match raw.f32 at
  decimation 1; DSA control DAQ required. Sim: 120 ppm recovered within 0.01 ppm; linear
  interpolation of 3 kHz content at 25.6 kS/s leaves about 3 % error (fine for load cells).
- **Analysis (`vcactl.analysis`, tools/frf_damping.py, tools/notch_profile.py).** Welch and
  period-synchronous H1; one-mode rational-fraction fit (Sanathanan-Koerner) with standard
  errors; ring-down fit between 0.8 and 0.05 of the envelope (the span must start after the
  peak and stop at the first fall below the low limit, or filter/Hilbert edge effects bias
  zeta); `damper_energy` (c_eq); notches greedy 1 dB steps, >= 3 control lines.
- **Sensor files.** `bk8230_001`, `bk8230`, `bk8206` from HBK product data BP 2080 / BP 2078,
  downloaded from bksv.com; the Nextcloud `Sensors/` has `Impact hammer/bp8206.pdf` and
  `Load cells/BK_8230-001_force_sensor.pdf`. The 8230 is +/-45 N (not 44).
  The clamp accelerometer has no file yet (`cantilever_driven` has the clamp channel commented
  out). Load cells: `k3d40_50n` (ME K3D40 50N, 1 mV/V, data sheet in the Nextcloud
  `Sensors/Load cells/`), used in `cantilever_magnets` and `cantilever_friction` (2 x 3 axes + drive_ref
  on the USB-6211 = 7 channels at 25.6 kS/s). Its 100 mV/N assumes a bridge amplifier set to 5 V
  at 50 N (not chosen yet); the axis names lc1_x ... depend on the mounting.
- **Still to do or check on hardware.** A 4-channel NiDaq run (channel order, per-channel IEPE);
  the 8230 at 2.1 mA; the PFI 4 -> PFI 0 trigger and `ai_conv_rate` on the USB-6211; the bridge
  amplifier (model, filter below fs/2); beam profiles (sine breakpoints, `ringdown_s` > 5 s);
  the antiresonance/force behaviour on the setup. Not implemented yet (proposal v2, Appendix E
  item 8): reading the Q2's HDF5 files into `vcactl.analysis`, the cosine correction, and
  aligning the Q2 record with the USB-4431's by the force both record (like analysis/sync.py
  does for the USB-6211 with the drive signal); the Q2's start pulse goes to a spare USB-6211
  input as a coarse check. Ommatidia's sample HDF5 file arrived 2026-12-07; its layout and what
  the import must add (point positions, cosine correction, analog resampling 1248/3125, quality
  flag) are in the project folder's `CLAUDE.md`, section 5.6 "Sample HDF5 file".
- **Physics notes kept for the analysis.** Force measured at the beam: tip/force is the free
  beam's FRF (no shaker damping); a coupled model (beam FE + 40 N/um stinger + 60 g armature)
  gives < 5 % force variation across mode 1 while the drive-point acceleration drops ~1000x at
  the held mode. Not finer control lines: 0.05 Hz at 51.2 kS/s is a 2^20 frame, > 5 min per
  correction, safety checks every 10 s. In ring-down the shaker acts on the beam as a damper
  of ~100-125 N s/m (estimate from the bare-table ring-down above; the shorted coil, (Bl)^2/R
  ~ 20 N s/m, is only ~1/6 of it), adding about 0.1/0.4-0.5/0.8-1.0/1.1-1.3/1.1-1.3 % to free
  modes 1-5 at 70 mm (the earlier 0.02/0.09/0.17 % counted the coil only). Measured at one
  frequency (~130 Hz); a current-mode amplifier would remove only the coil's share. `energy`
  (force x drive-point velocity) measures it.

## Open issues (to address later)

Found 2026-11-27 while writing the BK 4801/4812 client sheet (Nextcloud `Shakers/`).

- **Pre-flight force check ignores reduced amplifier output at low frequencies.**
  `safety.preflight_random` and `preflight_sine` compare one force (total mass x rms or
  peak acceleration) against `force_random_rms_n` / `force_sine_peak_n`, whatever the
  frequency. The BK 2707 gives full current (22 A rms) only from 40 Hz and 11 A at and below
  5 Hz (nothing specified in between). So a profile below 40 Hz can pass the check while it
  needs more force than the amplifier delivers. Example: 1 kg or more on the 4801/4812 between
  about 20 and 40 Hz. The client sheet assumes half force below 40 Hz. Possible fix: an
  optional frequency-dependent force derating in the shaker file (for example
  `force_full_from_hz = 40`, `force_low_fraction = 0.5`), applied per frequency (sine: peak
  force at each frequency; random: the force of the band below the corner against the reduced
  rating). Only the 4801/4812 + 2707 file needs it today; check the other amplifiers' manuals.
- **Pre-flight force check ignores the flexure force** (found 2026-12-16). The force is
  (moving mass + payload) x a only. Below the suspension resonance the flexure force k x
  dominates: `sine_sweep_lf` (0.1 g at 5 Hz, 1 mm peak) needs ~65 N on the 4801/4812 (measured
  ~65 N/mm, 2026-12-16), not 0.5 N. Harmless at that level, but a stronger low-frequency profile can pass
  the check while it needs much more force (and coil current) than computed. Possible fix: use
  |k - m w^2| x |x| per frequency (sine), or add k x_rms to the random force.
- **`bk4801_4812.toml` still holds the manual's values** (from the 2026-12-17 report, "Still to
  do" item 5): gain 14 A/V (measured 13.3) and flexure stiffness 21 N/mm (measured 55-60 N/mm;
  it feeds `payload_static_max_kg` and the payload/stroke comment table). Update with the user,
  then regenerate the payload tables and `shaker_comparison.pdf` (see "Payload limits").
- **Ramp start below the background** (2026-12-17): random runs start 12 dB below the target;
  on the 4801/4812 at -12 dB that is under the 2707's hum, and the run aborts on the rms error.
  `config/settings/no_ramp.toml` is the workaround. Possible fix: start a few dB above the
  noise floor measured in the pretest.
- **Outdated comment in `config/test_profiles/sine_sweep.toml`** (line 8): "The lowest frequency
  must be at least 2 lines (12.2 Hz with the default settings; raise daq.decimation …)". That
  was true with the old fixed frame size. `rates.auto_frame_size` now picks df <= f_lo / 2, so
  `vcactl check` passes a 5 Hz sine sweep and a 5 Hz random profile on bk4801_4812 + usb4431
  (frame 32768, df 1.56 Hz at 51.2 kS/s). Rewrite the comment: the 2-line rule only bites with
  a fixed `control.frame_size`.
