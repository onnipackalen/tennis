# Serve & Return, in the browser

A tennis match pricing model you can use without installing anything:
**https://onnipackalen.github.io/tennis/**. Type two players and it prices
the match. The model's own Python runs in your browser (Pyodide), on a
snapshot of its ratings as of 2026-11-15.

This repository is the built site only. It is made by `tools/build_site.py`
in the code repository, https://github.com/onnipackalen/serve-and-return,
so don't edit these files by hand.

## Licences

- Code: MIT, from serve-and-return.
- Data: `state.pkl.gz` and `model.json` hold ratings and match records
  derived from Jeff Sackmann's ATP archive, which is licensed CC BY-NC-SA 4.0
  (https://creativecommons.org/licenses/by-nc-sa/4.0/). They are shared under
  the same licence: free, non-commercial, with credit. Recent results come
  from tennisabstract.com and weather from Open-Meteo (ERA5).

For study only. Not betting advice.
