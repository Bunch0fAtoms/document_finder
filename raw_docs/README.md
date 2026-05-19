# raw_docs/

Drop the PDFs you want to index into this directory. The pipeline's first task
(`00_upload_docs.py`) uploads every `*.pdf` here to the Unity Catalog volume
defined by `volume_name` in `databricks.yml`.

PDF files in this directory are gitignored — they live only on your local
machine and in the UC volume after upload. Only this README is tracked.

If you already land PDFs in the UC volume via your own pipeline, set
`skip_upload=true` when deploying:

```bash
databricks bundle run data_pipeline -t databricks-dev --var app_name=doc-finder --var skip_upload=true
```
