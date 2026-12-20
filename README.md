# sealed-heads

Public fingerprints of a private, tamper-evident diary ("Sealed").

Each line of `heads.txt` is `YYYY-MM-DD <hex>`, where `<hex>` is the SHA-256 of the date
string followed directly by the SHA-256 (hex) of the newest diary line on that date.
The diary itself is private; this repository holds nothing else.

A later disclosed copy of the diary must contain, for every line here, a line whose hash
reproduces it. This shows that the disclosed diary extends every published state.
Limits: the owner of this repository can rewrite its history; third-party push records
(e.g. GH Archive) corroborate it. Entries after the newest fingerprint are not covered.
