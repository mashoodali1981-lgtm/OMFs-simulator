# OpenMaxilloAI

Open-source research prototype for oral and maxillofacial surgical visualization and future patient-specific simulation. The goal is to make research tooling accessible to dental hospitals, surgeons and educators, especially in resource-constrained settings.

## Current status
Version 0.1: local CT slice viewer, synthetic volume demonstration, and experimental intensity-based 3D surface visualization. No AI prediction or surgical simulation is implemented yet. No clinical validation or adoption metrics are available.

## Run locally
Use Python 3.10+ in a virtual environment:

```sh
pip install -r requirements.txt
streamlit run app.py
```

Start with the synthetic volume. Optional DICOM input supports a single regularly spaced series of classic single-frame CT slices. Do not upload identifiable patient data. Run locally, not on a public server. CBCT intensity values are not necessarily Hounsfield units; CBCT and enhanced multiframe inputs are not supported in this prototype.

## Roadmap
1. Validate DICOM geometry, orientation and anonymization across scanners.
2. Add clinician-reviewed segmentation of mandible, maxilla, teeth and neurovascular structures.
3. Add research-only virtual osteotomy and rigid segment manipulation.
4. Investigate biomechanical soft-tissue simulation and uncertainty estimation.
5. Integrate structured, de-identified pathology findings; evaluate multimodal models.
6. Conduct reproducible validation with specialists and obtain relevant approvals before clinical use.

## Safety
Research and education only. Not a medical device, diagnostic tool, surgical navigation system or validated treatment planner. Do not use for patient care. Surface extraction is a threshold demonstration, not anatomical segmentation. No patient data belongs in this repository.

## Contributing
Open an issue describing a reproducible improvement, test with synthetic data and submit a pull request. See ROADMAP.md. Source is released under the MIT license.
