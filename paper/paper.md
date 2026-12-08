---
title: 'SciWIn-Client: Reproducible Computational Workflows from the Command-line'

tags:
  - CWL
  - workflow
  - FAIRagro

authors:
  - name: Jens Krumsieck
    orcid: 0000-0001-6242-5846
    affiliation: 1
  - name: Antonia Leidel
    orcid: 0009-0007-1765-0527
    affiliation: 2
  - name: Xaver Stiensmeier
    orcid: 0009-0005-3274-122X
    affiliation: 3
  - name: Patrick König
    orcid: 0000-0002-8948-6793
    affiliation: 2
  - name: Florian Hoedt
    orcid: 0000-0002-6068-1659
    affiliation: "1,4"
  - name: Harald von Waldow
    orcid: 0000-0003-4800-2833
    affiliation: 1

affiliations:
  - name: Johann Heinrich von Thünen Institute, Braunschweig, Germany
    ror: 00mr84n67
    index: 1
  - name: Leibniz Institute of Plant Genetics and Crop Plant Research, Gatersleben, Germany
    ror: 02skbsp27
    index: 2
  - name: Bielefeld University, Bielefeld, Germany
    ror: 02hpadn98
    index: 3
  - name: PowerCo SE, Salzgitter, Germany (current affiliation)
    index: 4

date: XX XXXX 202X
bibliography: paper.bib
---

# Summary
SciWIn-Client is a command-line tool for creating, executing and managing  reproducible workflows using the _Common Workflow Language (CWL)_[@Crusoe.2022], developed within the FAIRagro consortium [@Ewert.2023] as part of the Scientific Workflow Infrastructure (SciWIn). It wraps ordinary shell commands and automatically generates CWL definitions, allowing scientists to write CWL using the familiar commands rather than hand-authoring verbose specifications.
Implemented in Rust for reliability, SciWIn-Client integrates natively with Git for version control and provenance tracking. It supports both local and remote workflow execution and is interoperable with the Workflow RO-Crate [@{Bacall.2026}] and Workflow Run RO-Crate [@Leo.2024] standards. 

# Statement of need
CWL standardizes the workflow features common to most workflow engines [@Crusoe.2022]. Its design emphasizes flexibility and machine readability but its verbose YAML-based syntax poses a substantial barrier to adoption among researchers unfamiliar with structured data formats. 

SciWIn-Client provides an intuitive command-line interface that automates CWL generation and management. It translates typical research computing tasks into structured, version-controlled workflow definitions, effectively allowing scientists to "write CWL by doing science."

# State of the field
Tools such as Nextflow [@DiTommaso.2017], Snakemake [@Molder.2021] and Galaxy [@Giardine.2005;@TheGalaxyCommunity.2024] are widely adopted within the scientific community, with a broad set of workflows especially for the OMICS-community (e.g. nf-core [@Ewels.2020;@Langer.2025]). In many agricultural research contexts data processing and analysis however still involve individually developed scripts and domain-specific workflows. 

Bringing such individual scripts into these is a substantial hurdle: Nextflow, requires learning the Groovy-based workflow DSL, Galaxy tools may need curation before they become available on a public usegalaxy.* server, with workflows authored for Galaxy are often coupled to the tools of a particular Galaxy instance.

CWL was introduced as a vendor-neutral, platform-agnostic standard, but bridges from established systems remain limited: Nextflow's cwl2nxf converter [@DiTommaso.2018] was discontinued as a prototype in 2025, Galaxy's CWL support has been an open draft since 2021 [@Soranzo.2021], and Snakemake's `--export-cwl` merely wraps a Snakemake call in CWL.
Beyond that, the CWL ecosystem is rather thin. While several established runners exist (e.g., cwltool, Toil [@Vivian.2017], REANA, and Arvados)[@{CommonWorkflowLanguage.b}], they are either WSL-dependent on Windows, incomplete, or outdated. Moreover, the space of authoring tools is sparse [@{CommonWorkflowLanguage.}]. Rabix offered a graphical editor (Rabix Composer)[@Kaushik.2016] but further development was made closed-source and moved into the Seven Bridges Platform [@RabixComposercontributors.2021]. The open-sourced version has been unmaintained for over 5 years and is significantly outdated. Many other generators like `scriptcwl` [@Van_der_zwaan.2019] (last commit 2020) are outdated as well or restricted to Python, Python argparse programs or webforms like `Janis` [@PMCCBioinformaticsCore.2023] (last commit 2023), `argparse2tool`[@Rasche.2024] (last commit 2024) or `ToolJig` [@Piccolo.2021]. The `zatsu-cwl-generator` [@Tanjo.2022] (last commit 2022) is the closest to our approach.

ReproZip [@Chirigati.2016], noWorkflow [@Pimentel.2017], and Sciunit [@TonThat.2017] also use execution traces, but to capture, package or reproduce an execution. They demonstrate that execution traces and runtime information can be used to support reproducibility and provenance capture. However, their primary objective is to capture, package, or reproduce information about an execution, whereas SciWIn-Client builds on this information to generate a machine-actionable workflow description.

# Software design
SciWIn-Client (short: `s4n`)is built around one design decision: a CWL `CommandLineTool` is created by observing a command's actual execution, rather than by parsing the command line or by filling in a form. A command line alone provides no information about which files are written, so a purely static approach (such as `zatsu-cwl-generator`) cannot produce the `outputs` of a tool. Everything else follows from this decision and the goal of seamlessly integrating into the researcher's existing mode of operation: using a terminal, scripts and Git. Git also enables interoperability with research data management frameworks such as DataPLANT's ARC [@DataPLANT.2025;@Weil.2023] format, a Git-based implementation of the RO-Crate standard[@SoilandReyes.2022]. 

![Overview of SciWIn-Client's architecture. \label{fig:overview}](assets/overview.png)

## Architecture
`s4n` is a thin command-line layer around the `sciwin` library, so that multiple frontends can be supported (\autoref{fig:overview}).
`sciwin` is organized into authoring (tool and workflow generation), execution, provenance, container resolution and repository handling. It combines three further libraries that were developed alongside it because no promising equivalent existed in the Rust ecosystem: `commonwl` (CWL parsing and an execution engine), `reana` (a client for the REANA [@Simko.2019] API) and `rocrate` (reading and building RO-Crates). 

Rust was chosen for practical reasons beyond type safety. It produces a single self-contained binary without a language runtime, which lowers the installation and configuration barrier for researchers, and it runs natively on Windows, Linux and macOS. The price is a smaller pool of potential scientific contributors compared to Python, and the need to implement a CWL engine instead of reusing an existing one.

## Authoring tools
When users invoke a command or script using the `s4n create` prefix, SciWIn-Client automatically generates a tool following a simple 4 step process:

1. Parse the command-line into `inputs` and `baseCommand` of a preliminary `CommandLineTool`.
2. Execut it locally ("probe") and use Git to detect changed files and directories, which become `outputs`. 
3. Add Requirements such as containers, network access, environment variables using `s4n create`'s command options. 
4. Post-process e.g.EDAM format annotation, path relativization and array input detection.

Example:
```bash
s4n create -c Dockerfile --container-tag pyplot --enable-network \
python3 code/plot_election.py --data data.csv --features features.json
```
would produce a `CommandLineTool` with two prefixed inputs as well as Docker- and Network-Requirements:
```yaml
#!/usr/bin/env cwl-runner

cwlVersion: v1.2
class: CommandLineTool

requirements:
- class: InitialWorkDirRequirement
  listing:
  - entryname: code/plot_election.py
    entry:
      $include: ../../code/plot_election.py
- class: DockerRequirement
  dockerFile:
    $include: ../../Dockerfile
  dockerImageId: pyplot
- class: NetworkAccess
  networkAccess: true

inputs:
- id: data
  type: File
  default:
    class: File
    location: ../../data.csv
  inputBinding:
    prefix: --data
- id: features
  type: File
  default:
    class: File
    location: ../../features.json
  inputBinding:
    prefix: --features

outputs:
- id: election
  type: File
  outputBinding:
    glob: election.png

baseCommand:
- python
- code/plot_election.py
```

A Git repository is required. However, version control is already best practice for the intended users. A `.gitignore` can be used to ignore temporary directories or files that may be created by the command.

While the system can automatically infer `inputs` and `outputs`, it also has inherent limits like hardcoded paths in the scripts. Therefore users also have the option to define `inputs` and `outputs` explicitly.

### Containers
To make the resulting CWL portable, a container can be attached either as an image reference or as a path to a local Dockerfile that is built on execution. For Python and R scripts, SciWIn-Client is able to resolve a container automatically from the project's dependency files (`requirements.txt`, `pyproject.toml`, `DESCRIPTION`) using a curated SBOM-based registry maintained by the project.

## Connecting tools
`s4n connect` links the output of one tool to the input of another by name or adds new workflow-wide `inputs` and `outputs`. The workflow is therefore built incrementally from tools that already exist, and the generated CWL Workflow stays a plain, editable document. 

## Workflow Execution
`s4n execute` runs a CWL document, Workflow RO-Crate [@{Bacall.2026}] or Workflow Run RO-Crate [@Leo.2024] on the backend selected with `--engine` (\autoref{tbl:backends}).

: Overview of available backends.\label{tbl:backends}

| Backend | Purpose |
| --- | --- |
| `local` | Runs on the researcher's machine. Steps with a `DockerRequirement` run in Docker, Singularity or Podman. |
| `docker` | Runs every step in a container through the local Docker daemon. |
| `tes` | Submits tasks to a GA4GH Task Execution Service (TES) 1.1 server [@Kanitz.2024]. |
| `reana` | Submits the workflow to a REANA instance. (Not part of `commonwl`) |

`commonwl`'s backends pass 99% of the CWL conformance tests (97% required), tracked in CI.

## Trade-offs and limitations
- A Git repository is required, and observation only captures effects visible in the working tree.
- Authored tools are only as portable as their container definition. Without a container, a tool depends on the local environment.
- The tool targets command-line driven workflows. Interactive or graphical programs cannot be recorded.

# Research impact statement
SciWIn-Client was used within FAIRagro to build the workflow for Use Case 6  (high-throughput crop growth simulation) [@Gitahi.2026;@Gitahi.2026b]. The resulting workflow was published on WorkflowHub [@Gustafsson.2025;@Gitahi.2026b] and annotated using DataPLANT tooling, which shows that SciWIn-created workflows can be moved into ARC-based research data management [@Brilhaus.2026]. Workflows can be executed on the FAIRagro REANA instance operated in the de.NBI Cloud.

SciWIn-Client has been presented to agricultural and life science researchers at CoRDI 2025 [@Krumsieck.2025;@Krumsieck.2025b], in a hands-on workshop at the Boosting Biodata Bootcamp 2026 [@Leidel.2026], and at further events including the NFDI4LS Conference and the FAIRagro Community Summit [@Krumsieck.2025c;@Krumsieck.2025d;@Krumsieck.2026b;@Krumsieck.2026].

The release binaries have been downloaded more than 1700 times as of October 2026 ([Collected download data](https://github.com/fairagro/m4.4_metrics)). The supporting libraries `commonwl`, `reana` and `rocrate` are published separately on `crates.io`.

# CRediT authorship contribution statement

**Jens Krumsieck**: Conceptualization, Methodology, Software, Validation, Writing - Original Draft, Writing - Review & Editing, Visualization, 
**Antonia Leidel**: Conceptualization, Methodology, Software, Validation, Writing - Original Draft, Writing - Review & Editing, Visualization, 
**Xaver Stiensmeier**: Conceptualization, Methodology, Validation, Writing - Original Draft, Writing - Review & Editing, 
**Patrick König**: Conceptualization, Methodology, Project administration, 
**Florian Hoedt**: Conceptualization, Funding acquisition, 
**Harald von Waldow**: Conceptualization, Methodology, Writing - Original Draft, Writing - Review & Editing, Supervision, Project administration

# Acknowledgements 
We gratefully acknowledge the financial support of the German Research Foundation (DFG) – project number 501899475.

This work was supported by the de.NBI Cloud within the German Network for Bioinformatics Infrastructure (de.NBI) and ELIXIR-DE (Forschungszentrum Jülich and W-de.NBI-001, W-de.NBI-004, W-de.NBI-008, W-de.NBI-010, W-de.NBI-013, W-de.NBI-014, W-de.NBI-016, W-de.NBI-022).

# AI usage disclosure
Claude Code was used to suggest condensed wording for parts of the paper; all text was reviewed and edited by the authors.
Claude Code was used as assistant to help with implementation of individual parts. It was mainly used for code generation, refactoring and documentation. All commits and pull requests are reviewed by the core developers and often iterated on multiple times; therefore, all content in the repository represents the effort and judgment of the authors.

# References
