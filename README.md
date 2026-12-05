# Embedded Design Framework for Competition Vehicles

A design framework for developing **low-voltage embedded electronic systems in student competition
vehicles** — Baja SAE, Formula SAE / Formula Student and similar — built so that a project survives the
yearly turnover of team members.

This repository holds the framework itself (process, artifact templates, tailoring rules) and the
undergraduate thesis that proposes and applies it. The reference application — the CAN bus data
acquisition and telemetry system of the Poli Baja team — lives in
[**baja-can-telemetry**](https://github.com/competition-embedded-framework/baja-can-telemetry).

> **Status:** work in progress. The framework documents, the artifact templates and the thesis PDF
> will be published here once the final versions are approved.

## Why

University competition teams renew a large share of their members every season. In embedded
electronics this usually means each new group starts over: requirements, design decisions and test
results leave with the people who made them. The framework makes that knowledge explicit and
traceable, so the next team inherits a baseline instead of a blank page.

## The framework at a glance

Development is organised in **seven phases**:

1. **Prerequisites:** scope, stakeholders, competition rules, team constraints
2. **Architecture and topology:** system decomposition, modules, buses (e.g. CAN)
3. **Hardware and firmware**
4. **Software and interfaces**
5. **Electrical power supply**
6. **Validation:** bench and track tests, fault injection
7. **Documentation:** a baseline the next team can pick up

The phases are tied together by:

- **Transition criteria:** what must be true before moving to the next phase
- **A traceability matrix:** every requirement linked to its design and its test
- **Decision records:** why each choice was made, and what was rejected
- **Artifact templates** and **tailoring rules** that scale the process to the size of the team

Environmental requirements and tests are based on the **ISO 16750** series and on the competition
rules. The framework was built following the **Design Science Research Methodology (DSRM)**.

## Planned contents

| Folder | What will be there |
|---|---|
| `framework/` | Phase descriptions, transition criteria, tailoring rules |
| `templates/` | Artifact templates: requirements, traceability matrix, decision records, test reports |
| `thesis/` | Thesis PDF (also attached to a GitHub Release) and how to cite it |

## Thesis

*Desenvolvimento e aplicação de um framework de projeto para sistemas eletrônicos embarcados em
veículos de competição* (Development and application of a design framework for embedded electronic
systems in competition vehicles). Undergraduate thesis in Electrical Engineering (Electronics and
Computer Systems), Escola Politécnica da Universidade de São Paulo, 2026.

Advisor: Prof. Dr. Renato Machado Monaro.

## Authors

- **Calebe Mignella Gutirrez** — [CalebeMG](https://github.com/CalebeMG)
- **Rodrigo Massao Tibana** — [massaotibana](https://github.com/massaotibana)

## License

Documents and templates: [CC BY 4.0](LICENSE). Use and adapt them for your team; just credit the
authors.
