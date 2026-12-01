# WIC-MAD data format

`index.json` contains metadata, tactics, and summaries. Each tab loads its own JSON file:

`techniques.json`, `groups.json`, `software.json`, `campaigns.json`, `mitigations.json`, `detections.json`, `data_sources.json`, `vulnerabilities.json`, `capec.json`, `observed.json`, `fingerprints.json`, `attribution.json`, `entity_index.json`, `tactics.json`.

`attribution.json` contains the confidence model, actor-class definitions, per-event assessments, and candidate group links. Groups in `groups.json` include `attribution_links` showing observed event classes, actor classes, and capped link confidence. Attribution is a lead-generation aid, not proof of actor identity.

`wic-mad.json` is the combined database. CSV exports are included in the archive.

IDs follow MITRE ATT&CK where applicable (`T####`, `G####`, `S####`, `C####`, `M####`, `DET####`). Observed data is aggregated and does not include raw IPs.
