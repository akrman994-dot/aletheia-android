ALETHEIA 5.0 — PROJECT PACKAGE

Included:
- Claims and evidence/source management
- Multiple claim links per evidence
- Support / oppose / context classifications
- Search and filtering
- Manual methodology review fields: relevance, method clarity, transparency, independence/conflicts, recency
- Source library and activity history
- Data-quality warnings and duplicate-title checks
- Knowledge relationship graph
- JSON import/export with compatibility for earlier Aletheia data

Limitations:
- Local-first browser app; no accounts, cloud sync, hosted database, external DOI lookup, automatic source verification, or connected AI research engine.
- PWA installation and service-worker caching require HTTPS hosting (or localhost). Opening index.html directly works, but file:// does not support service workers.
- Data is stored in browser localStorage. Export backups regularly. Do not clear browser/app storage before exporting.
- The existing storage key aletheia_v01_data is preserved for compatibility.
- This build has not been device-tested on the user's Android phone. JavaScript syntax and automated structural checks are still required.

Run:
Open index.html in a modern browser or Acode Preview.
