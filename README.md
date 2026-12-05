# Cargo Secure Tracking and Monitoring System (CTS)

An open threat model and secure reference architecture for cargo tracking and monitoring, for small and mid-size freight carriers, brokers and logistics companies with no security team.

**Author:** Muhammad Amman Zaheer ([ORCID 0000-0001-8803-8158](https://orcid.org/0000-0001-8803-8158))
**DOI:** [10.5281/zenodo.24108148](https://doi.org/10.5281/zenodo.24108148)

## Who this is for
- Small trucking and carrier companies
- Freight brokers and dispatch operations
- Logistics firms without an in-house security team

## What's inside
| File | What it is |
| --- | --- |
| `CTS_Threat_Model.jpg` | Attack paths, trust boundaries and mitigations |
| `Arch - Log Cargo.jpg` | System overview |
| `threat-model.md` | Written version of the threat model |
| `LICENSE` | MIT License |
| `CITATION.cff` | Citation metadata |

## US terms
CTS keeps its own model. This table only adds the US names.

| CTS term | What it means in CTS | US term |
| --- | --- | --- |
| E-Bill | Electronic shipment bill | Bill of lading (BOL), electronic BOL (e-BOL) |
| E-Bility Part-A | Load and pickup authorization | Load details on the BOL / rate confirmation |
| E-Bility Part-B | Vehicle and driver assignment | Carrier, truck and driver assignment at pickup |
| Carrier identity check | Verify who is collecting the load | Carrier vetting with FMCSA MC and USDOT numbers |
| Fictitious pickup | Fraudster collects cargo | Fictitious pickup, double brokering, load board fraud |

## How to use
Read the diagram first to see where your own systems fit, then work through the threats in `threat-model.md` in order and apply the mitigations that match your setup.

## How to cite
Zaheer, M. A. (2026). *Cargo Secure Tracking and Monitoring System: Threat Model and Reference Architecture* (v0.3). Zenodo. https://doi.org/10.5281/zenodo.24108148

GitHub also shows a "Cite this repository" button, generated from `CITATION.cff`.

## Sources
Public US material that shows the problem (links to be added).

## License
Released under the MIT License (see `LICENSE`).

## Contributing
Issues and pull requests are welcome.
