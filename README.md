# Invenra ADC Capital Map — Layer 1.9 Registry v2

Premium Streamlit application for mapping clinical-trial activity across ADC-relevant targets.

## Layer 1.9 changes

- Expanded ADC target registry to 87 relevant targets.
- Added registry metadata fields:
  - target category
  - indication focus
  - registry confidence
  - asset expansion status
  - source basis
- Hardened aliases with gene symbols, common name variants, and known ADC asset names where available.
- Added audit-ready registry table in the app.
- Preserved Layer 1.8 premium header, controls, future-start calendar, basket momentum, sponsor-by-target, and trial evidence views.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Data layer

The target registry is currently stored in `data/adc_targets.csv` for portability. The app structure is intentionally modular so this registry can later be moved into Postgres, Supabase, or a scheduled backend service without rewriting the UI.

## Layer 1.5 additions

This build adds inferred clinical intelligence derived from ClinicalTrials.gov protocol fields and text fields:

- Modality classification (ADC, bispecific/biparatopic ADC, radioconjugate, CAR-T/cellular therapy, bispecific/TCE, antibody/mAb, small molecule/other)
- Payload-family hints when trial text exposes recognizable terms (DXd/Topo-I, SN-38, MMAE, MMAF, maytansinoid, PBD, duocarmycin, calicheamicin)
- Combination strategy detection (checkpoint, chemo, targeted, radiation, multi-agent)
- Line-of-therapy inference (frontline, 2L, 3L+, relapsed/refractory, adjuvant/maintenance)
- Sponsor conviction scoring by target and sponsor
- Asset-level intervention tracking
- Termination/withdrawal/suspension risk signals

These are directional intelligence fields. They should be treated as protocol-text-derived signals and later enriched with PubMed, company pipelines, press releases, conference data, and manual scientific review.
