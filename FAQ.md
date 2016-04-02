## Extension DomainExport

**[Ich kann mich nicht anmelden, es kommt immer wieder das Anmeldefenster. Muss ich irgendwo in der Konfiguration noch etwas ändern?](https://www.df.eu/forum/project.php?issueid=1654#note11523)**
* Es wird i. d. R. keine Config benötigt
* Damit die HTTP-Auth funktioniert, muss das .htaccess-File vorhanden sein. Das liegt im Repo, ist das mit übernommen?
* Hat der Benutzer mit dem Du Dich authentifizierst API-Rechte freigeschaltet? (RP² -> Gruppen -> Wenn Du "admin" bist "admin" öffnen -> Alle Haken bei bbDomain gesetzt? Behelfsweise ggf. mal alle Haken setzen, auch wenn ich die anderen Module eg. nicht brauche)
* PHP 5.6 Standard (ohne fast-cgi?)
* Liegt das Script auf oberster ebene einer Domain?
* Das Script fordert https. Idealerweise also unter einer Subdomain mit Wildcard-Zertifikat betreiben, sonst die dF-Standard-Meldung wegklicken
* Das Script muss auf dem Server in dem Auftrag betrieben werden, in dem das RP² betrieben wird
* Mein Logging ist leider noch optimierungsfähig, aber was wird in der logs/ gemeldet?