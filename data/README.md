# Public data used by the Coin Moino app

`tr-cpi.json` — Turkish consumer price index (TÜFE) monthly % changes, as published by TÜİK
and tabulated by the Central Bank of the Republic of Türkiye (TCMB, "Tüketici Fiyatları").
The app uses it to show inflation-adjusted (real) returns. A copy is bundled in the app;
this file lets new months arrive without an app update.

Update after each monthly TÜİK release (around the 3rd of the month): add the new
`"YYYY-MM": change` entry and set `updated`.
