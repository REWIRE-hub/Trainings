---
title: RO-Crate
description: Package research data, code and their metadata together, in a way that both people and machines can read.
type: Tools
page_id: ro_crate
---

## What it is and when it is useful

[RO-Crate](https://www.researchobject.org/ro-crate/) is a lightweight way to package research outputs (data, code, workflows) together with their metadata. A crate is a folder with your files plus one metadata file, `ro-crate-metadata.json`, that describes what is in the folder, who made it and how the parts relate.

RO-Crate is useful when:

- you share or archive data and want it to stay understandable and FAIR;
- you want to record which data, code and workflow run produced a result;
- you deposit research outputs in a repository and want rich, machine-readable metadata.

## How it works

The metadata file uses JSON-LD with the [schema.org](https://schema.org) vocabulary. It describes the crate itself (the root `Dataset`) and each file in it.

A minimal example: a data set and the code that analyses it, packaged as one crate.

```
my-crate/
├── data.csv                 # the data set
├── analysis.py              # the analysis code
└── ro-crate-metadata.json   # the metadata
```

The `ro-crate-metadata.json` describes the crate and both files. The analysis script is typed as both a `File` and `SoftwareSourceCode`:

```json
{
  "@context": "https://w3id.org/ro/crate/1.3/context",
  "@graph": [
    {
      "@id": "ro-crate-metadata.json",
      "@type": "CreativeWork",
      "conformsTo": { "@id": "https://w3id.org/ro/crate/1.3" },
      "about": { "@id": "./" }
    },
    {
      "@id": "./",
      "@type": "Dataset",
      "name": "Daily temperature analysis",
      "description": "Temperature measurements from a small experiment, and the code that computes the daily mean temperature.",
      "datePublished": "2027-01-01",
      "license": { "@id": "https://creativecommons.org/licenses/by/4.0/" },
      "hasPart": [
        { "@id": "data.csv" },
        { "@id": "analysis.py" }
      ]
    },
    {
      "@id": "data.csv",
      "@type": "File",
      "name": "Temperature measurements",
      "description": "Hourly temperature readings in degrees Celsius.",
      "encodingFormat": "text/csv"
    },
    {
      "@id": "analysis.py",
      "@type": ["File", "SoftwareSourceCode"],
      "name": "Analysis script",
      "description": "Reads data.csv and computes the daily mean temperature.",
      "programmingLanguage": "Python",
      "encodingFormat": "text/x-python"
    }
  ]
}
```

You can also create the same crate with the [rocrate Python package](https://pypi.org/project/rocrate/):

```python
from rocrate.rocrate import ROCrate

crate = ROCrate()
crate.name = "Daily temperature analysis"
crate.add_file("data.csv", properties={
    "name": "Temperature measurements",
    "encodingFormat": "text/csv",
})
crate.add_file("analysis.py", properties={
    "@type": ["File", "SoftwareSourceCode"],
    "name": "Analysis script",
    "programmingLanguage": "Python",
})
crate.write("my-crate")
```

## How to get started

1. **Pick one research output** to package, for example the data and code behind one figure. Put the files in one folder.
2. **Create the metadata file.** Either copy the example above into `ro-crate-metadata.json` in that folder, or install the Python package with `pip install rocrate` and use the script above.
3. **Describe the crate as a whole:** give it a name, a description, a licence and a publication date.
4. **Add an entry for each file** and list it under `hasPart`. Add authors as `Person` entries if you want them credited.
5. **Share the crate:** zip the folder and deposit it in a repository such as Zenodo, or keep the metadata file next to your files in a git repository.

## Further resources

- [Packaging Data with RO-Crate](https://www.researchobject.org/packaging_data_with_ro-crate/): a tutorial that guides you through building a simple RO-Crate
- [FAIR data and provenance with RO-Crate and Galaxy](https://gallantries.github.io/video-library/modules/ro-crate): videos and tutorials, including RO-Crate in Python and Workflow Run RO-Crate
- [Improving FAIRability of your research outcomes with RO-Crates and Bioschemas](https://philreeddata.github.io/acmrep25/3_ro-crate): an introduction to RO-Crate and JSON from ACM REP '25
- [Webinar: Unlocking the Power of RO-Crate for FAIR Research Data](https://youtu.be/tAR-JNN3EbA): how RO-Crate makes research data more FAIR (FAIR-EASE)
- [Webinar: Building diverse FDO Collections using RO-Crate](https://youtu.be/5GYdN5B1tc8): an overview of RO-Crate and its implementations ([slides and transcript](https://doi.org/10.5281/zenodo.7828632))
