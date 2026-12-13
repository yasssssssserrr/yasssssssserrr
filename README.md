## Hi, I'm Yasser 👋

M.Sc. student in Medical Computer Science at Universität zu Lübeck (ongoing), B.Sc. Applied Computer Science from HAW Hamburg.

I build healthcare interoperability software: FHIR apps and services, HL7 v2 feeds, and the German and Swiss profiles they have to conform to. The first eleven projects below have tests and a CI run you can open.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [smart-ckd-monitor](https://github.com/yasssssssserrr/smart-ckd-monitor) | SMART on FHIR app and CDS Hooks service that stage chronic kidney disease on the KDIGO 2024 heat map, check renal dosing and verify the EHR's JWT | Java, Spring Boot, HAPI FHIR, React, TypeScript |
| [fhir-isik-mii-validator](https://github.com/yasssssssserrr/fhir-isik-mii-validator) ([live demo](https://yptqctlpf66hmcpweakkzmdz2e0zrxqy.lambda-url.eu-north-1.on.aws/)) | Validates FHIR R4 resources against the German ISiK and MII profiles and the Swiss CH IPS and CH EMR profiles, with a readable report | Java, HAPI FHIR |
| [ch-ips-viewer](https://github.com/yasssssssserrr/ch-ips-viewer) | SMART on FHIR viewer for Swiss emergency patient summaries in German, French and Italian, where a missing section is never shown as a negative finding | TypeScript |
| [hl7v2-fhir-omop-pipeline](https://github.com/yasssssssserrr/hl7v2-fhir-omop-pipeline) | HL7 v2 and point-of-care lab feeds from two hospitals to FHIR R4 with LOINC, then to OMOP CDM, with a data quality dashboard (synthetic data) | Java, HAPI FHIR, DuckDB |
| [kodier-check](https://yasssssssserrr.github.io/kodier-check/) ([code](https://github.com/yasssssssserrr/kodier-check)) | ICD-10-GM and OPS 2026 code browser and a plausibility checker for § 21 KHEntgG case files, with every rule traced to the BfArM or InEK source; runs in the browser (synthetic data) | TypeScript |
| [fhir-terminology-service](https://github.com/yasssssssserrr/fhir-terminology-service) ([live demo](https://ulplk6cfsuuashtrii6wpip27e0hrjeq.lambda-url.eu-north-1.on.aws/fhir/metadata)) | FHIR R4 terminology server: ValueSet $expand and $validate-code, CodeSystem $lookup, ConceptMap $translate. Ships small LOINC and ICD-10-GM samples; SNOMED CT loads from your own licensed release | Java, HAPI FHIR, Docker |
| [fhir-bulk-export-client](https://github.com/yasssssssserrr/fhir-bulk-export-client) | SMART Backend Services authorization and a FHIR Bulk Data $export client | Java |
| [mirth-hl7v2-to-fhir](https://github.com/yasssssssserrr/mirth-hl7v2-to-fhir) | Mirth Connect channel pack that turns HL7 v2 ADT and ORU messages received over MLLP into FHIR R4 resources on HAPI FHIR | Mirth Connect, JavaScript |
| [fhir-coding-mcp](https://github.com/yasssssssserrr/fhir-coding-mcp) | MCP server that lets an LLM check ICD-10-GM and LOINC codes against the terminology service above and the § 21 KHEntgG rules of kodier-check, with an evaluation of invented codes (so far run only with a mock model) | TypeScript, MCP |
| [Veriscope](https://xai-toolbox.amplify.app) ([code](https://github.com/yasssssssserrr/xai-toolbox-ts)) | Heat maps of what medical imaging models look at, and tests of whether they can be trusted: CT segmentation (TotalSegmentator), chest X-ray classification and detection, each compared with a map that knows only the usual location | Python, PyTorch |
| [fhir-covid19-screening-questionnaire](https://github.com/yasssssssserrr/fhir-covid19-screening-questionnaire) | A children's COVID-19 screening questionnaire as FHIR R5 Questionnaire, QuestionnaireResponse and Provenance signature | Java, HAPI FHIR |
| [mirth-HL7v2-from-db](https://github.com/yasssssssserrr/mirth-HL7v2-from-db), [mirth-dicom-orthanc-roundtrip](https://github.com/yasssssssserrr/mirth-dicom-orthanc-roundtrip) | Course exercise solutions: Mirth Connect channels that build HL7 v2 from a database, and a DICOM round trip through Orthanc | Mirth Connect, Orthanc |

Imaging and ML work: [sonobox-reconstruction-lab](https://yasssssssserrr.github.io/sonobox-reconstruction-lab/) is a live demo of 3D reconstruction from robot-tracked ultrasound, and [eCTD-Module1-Checker](https://yasssssssserrr.github.io/eCTD-Module1-Checker/) compares regional eCTD Module 1 structures.

## How the projects relate

Mostly they are separate projects that each run on their own. The arrows show the connections that exist, and nothing else.

```mermaid
flowchart LR
    feed["HL7 v2 and POCT lab feeds<br/>(synthetic)"] --> pipe["hl7v2-fhir-omop-pipeline"]
    pipe --> fhir[("HAPI FHIR R4")]
    pipe --> omop[("OMOP CDM<br/>DuckDB")]
    tx["fhir-terminology-service<br/>ValueSet, CodeSystem, ConceptMap"]
    pipe -. "same reviewed<br/>lab code to LOINC table" .- tx
    val["fhir-isik-mii-validator<br/>ISiK, MII, CH IPS, CH EMR"]
    val -. "optional --tx-server" .-> tx
    chv["ch-ips-viewer"] -- "optional POST /api/validate" --> val
    ckd["smart-ckd-monitor"] -- "SMART launch, CDS Hooks" --> ehr["EHR / FHIR server"]
```

- The pipeline and the terminology service share one table, copied (not linked): the terminology service serves the pipeline's reviewed mapping of local lab codes to LOINC as a ConceptMap. The pipeline does not call it.
- The validator can check external codes against a terminology server (`--tx-server`). It is tested against a stub in the validator's tests, and was tried once by hand with the CLI against the terminology service's sample data (not with a full release).
- The Swiss viewer can send a Bundle to a validator instance and show its report.
- `smart-ckd-monitor` and `fhir-covid19-screening-questionnaire` stand alone.

## Tools

Java · Python · TypeScript · Spring Boot · HAPI FHIR · HL7 v2 · FHIR (R4, R5) · SMART on FHIR · CDS Hooks · OMOP · DICOM · Mirth Connect · Orthanc · PyTorch · scikit-learn · Docker · Maven · Gradle · GitHub Actions

## Contact

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ibourk2000@gmail.com)
