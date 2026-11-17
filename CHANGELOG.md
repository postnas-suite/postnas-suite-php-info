## Unreleased
- Kompatibilität mit PHP 7.4 bis 8.6 getestet
  - Keine NULL-Werte mehr als Parameter von String- und Float-Functions
  - Abbruch mit Fehlermeldung statt TypeError bei fehlgeschlagener DB-Verbindung oder -Abfrage
  - `pg_last_error()` mit Connection aufrufen
  - Validierung der URL-Parameter gegen Array- und NULL-Werte abgesichert
  - Division durch Null bei der Flächenumrechnung vermieden

## v6.0.0
- Skripte sind kompatibel mit GID6 ([PR#1](https://github.com/postnas-suite/postnas-suite-php-info/pull/1))
- Übernahme der PHP Infoskripte von http://trac.wheregroup.com/PostNAS/browser/trunk/info/info/alkisn


