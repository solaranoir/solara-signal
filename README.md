# SolaraSignal

**RF signal intelligence for Radio Atlas**

SolaraSignal is a planned research module for detecting, characterizing and classifying radio-frequency signals from bounded recordings. It brings digital signal processing, reproducible RF datasets and statistical evaluation into Radio Atlas, with an emphasis on explicit uncertainty and unknown-signal handling.

> **Status:** Planning. The capabilities below describe the development roadmap, not an implemented or validated classifier.

## Initial release

The first research-grade release targets offline, reproducible detection and coarse signal-family classification. Live streaming, fine-grained protocol subtypes and production-scale GPU inference are later objectives.

- Validated IQ or spectrogram inputs and SigMF-compatible metadata.
- Power spectral density (PSD), short-time Fourier transform (STFT) and spectrogram generation.
- Energy/CFAR-style baseline detection and signal segmentation.
- Time/frequency bounds, occupied bandwidth and noise-floor estimates.
- Versioned, labeled capture datasets with provenance and unknown/ambiguous labels.
- Baseline family/modulation classification with confidence calibration and abstention.
- Evaluation across SNR, receivers, sites and capture sessions.
- Radio Atlas upload-to-visualization workflow with waterfall detection overlays.

## Proposed workflow

```text
Bounded RF recording + metadata
        ↓
Input validation / capture provenance
        ↓
DSP preprocessing / PSD / STFT
        ↓
Detection and segmentation
        ↓
Feature extraction / classification
        ↓
Versioned detection events + uncertainty
        ↓
Radio Atlas visualization and evaluation
```

Detection establishes candidate signal presence and boundaries; classification estimates a supported family or modulation. Neither guarantees unique emitter identity, payload interpretation or calibrated received power.

## Proposed architecture

```text
backend/app/api/routes/solarasignal.py
backend/app/solarasignal/
    schemas/  ingest/  dsp/  detectors/
    features/  classifiers/  evaluation/  training/
    service.py
backend/tests/solarasignal/
backend/docs/architecture/solarasignal/
frontend/src/features/solarasignal/
```

Keep DSP and evaluation logic independent of HTTP and UI. Reconcile these proposed boundaries with Radio Atlas conventions before implementation. Analysis, model-discovery and evaluation routes are planned; exact endpoint names remain to be approved.

## Development roadmap

| Phase | Planned outcome |
|---|---|
| 1 · Weeks 1–2 | Versioned contracts, taxonomy and capture fixtures |
| 2 · Weeks 3–5 | Repeatable DSP and detection MVP |
| 3 · Weeks 6–8 | Auditable dataset and leakage-resistant splits |
| 4 · Weeks 9–11 | Reproducible classification baselines |
| 5 · Weeks 12–15 | Advanced classification only if held-out results improve |
| 6 · Weeks 16–18 | Radio Atlas API and visualization integration |
| 7 · Weeks 19–22 | Operational hardening and controlled deployment |

The roadmap estimates 14–22 focused developer-weeks, contingent on hardware and labeled capture availability. A useful early checkpoint is the offline detector at the end of Phase 2, before classification research begins.

## Resources and getting started

1. Review `SolaraSignal_Development_Roadmap.pdf` and audit the existing Radio Atlas repository.
2. Define supported capture formats, label hierarchy, unknown policy and acquisition/privacy rules.
3. Establish synthetic tones and bursts for deterministic DSP tests.
4. Implement and benchmark detection before training classifiers.
5. Collect appropriately licensed or controlled real captures with receiver, gain, frequency, device and session metadata.
6. Follow the parent repository's setup and test commands once integration is established.

Suggested initial tooling (not yet approved): Python, NumPy, SciPy, pytest and existing Radio Atlas API tooling. Synthetic fixtures can support initial DSP development without an SDR; representative real recordings are needed for meaningful classification validation. GPU and large-scale streaming infrastructure are not initial requirements. Storage and memory requirements depend on sample rates, capture duration and formats.

## Scientific evaluation

| Dimension | Measures |
|---|---|
| Detection | Precision, recall, false alarms per time-bandwidth unit, misses versus SNR |
| Classification | Macro-F1, per-class recall, confusion matrix, top-k accuracy |
| Unknown handling | False acceptance of unseen classes, selective accuracy versus coverage |
| Robustness | Unseen devices, sites, sessions, gain, interference and SNR |
| Calibration | Reliability diagrams, calibration error or Brier score |
| Performance | Processing seconds per RF-second, p95 latency, peak RAM and storage cost |

Split data by session/device/site rather than randomly splitting correlated windows. Keep independent real-world holdouts. Retain advanced models only when they improve held-out performance and reliability over simpler baselines. Report ambiguous and unknown signals rather than forcing a confident classification.

## Integration with SolaraEcho

SolaraSignal may publish a versioned `detection_event` containing capture ID, time window, center frequency, occupied bandwidth, receiver location when known, power estimate type and uncertainty. Shared experiment/observation identifiers and model/dataset versions support reproducibility.

SolaraEcho may consume validated observation summaries, but detection events alone do not establish unique transmitter identity, calibrated RSSI, path loss or angle of arrival. The two modules retain independent scientific contracts.

## Scope and responsible use

The initial release excludes guaranteed identification of all emitters, decryption, payload decoding, user tracking, communications interception, unsupported fine-grained subtype claims, continuous wideband monitoring at scale and a joint SolaraEcho/SolaraSignal model. Use authorized or appropriately licensed captures, preserve provenance and document acquisition/privacy rules.

## Project documentation and references

- `SolaraSignal_Development_Roadmap.pdf` — source roadmap, implementation epic SS-001 through SS-007, evaluation gates and integration contract.
- [SigMF specification](https://sigmf.org/) — suggested metadata reference; confirm supported revision before implementation.
- [SciPy signal processing documentation](https://docs.scipy.org/doc/scipy/reference/signal.html) — suggested implementation reference.

## Contributing and licensing

Link changes to roadmap stories, document DSP/model assumptions, preserve dataset provenance and provide reproducible acceptance evidence. Review scientific claims independently. Follow Radio Atlas contribution and licensing policies and dataset-specific license terms; no independent license is asserted here.
