## Pilot Study on a Unified SCOPE Knowledge Graph for Scholarly Metadata 

In a pilot study, we investigated the extent to which existing schemata support scholarly metadata. We created an initial version of a unified schema, the SCOPE open semantic schema (SCOPE-OSS) to represent metadata for papers, datasets, models, and source code. The SCOPE-OSS schema is based on the experience at GESIS for schema definitions like DDI [BCW+12], the expertise of UULM in modeling formal ontologies, e.g., [SSF+11], other research activities such as GSAP [OZG+23], HyperPie [SOA+24] and Auto-PyTorch Tabular [ZLH21]. We also asked stakeholders, like young researchers, to identify use cases and attributes they would like to see supported and extracted.
The result is an initial version 0.1 of the schema towards a unified SCOPE knowledge graph for scholarly metadata. It is depicted in Figure 1 and reuses in its core ML Schema with our extensions and reuses PROV-O as provenance ontology to model relations such as a measurement comes from a specific experimental run in an implemented environment. Figure 1 shows a high-level abstraction of the ontology. The colors indicate: white for meta-level entities, gray for paper-specific entities, purple for code-specific entities, and finally orange for provenance-related entities. The schema is formally defined in the Web Ontology Language (OWL) and axiomatized using description logics. 

![Figure 1: Abstract depiction of the SCOPE unified knowledge graph schema for representing metadata of scholarly artefacts.](./figures/high-level-ontology-scope-oss.png)

We use this initial schema for an SCOPE knowledge graph to create annotations for 14 example publications in PDF from the HyperPie dataset (5 publications) and GSAP-NER dataset (9 publications); both datasets focus solely on PDF publications. Thus, for the pilot study we added the corresponding source code repositories to produce example annotations spanning the publication PDF and the code. Each publication along with the corresponding and code, provides a JSON metadata file following the schema depicted in Figure 1. The publications with the created annotations from the paper PDF and code will serve as the initial test set for the project.





