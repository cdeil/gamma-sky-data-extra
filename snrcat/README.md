# SNRcat

A copy of the SNRcat catalogue (http://snrcat.physics.umanitoba.ca) as downloaded on 2026-12-05 (SNRcat's data date: 2026-12-02), together with a FITS version of the same tables.

SNRcat is the work of G. Ferrand, S. Safi-Harb and the SNRcat team. If you use it, cite Ferrand & Safi-Harb (2012), Advances in Space Research 49, 1313, and the URL http://snrcat.physics.umanitoba.ca, as they ask.

- `SNRcat-SNR.csv`, `SNRcat-OBS.csv`: SNRcat's CSV exports of its remnant and observation tables, unchanged.
- `snrcat.fits.gz`: the same two tables as a gzip-compressed FITS file with the binary tables `SNR` and `OBS`: typed columns, units, a description per column and null values.
- `catalog.json`: the same rows as JSON, as [gamma-sky.net](https://gamma-sky.net) reads them.
