# NGames – cPanel Git deployment pilot

Pilot projekat za testiranje Git integracije sa cPanel hostingom, kontrolisanog deployment-a, ažuriranja i rollback procedura, bez uticaja na produkciono okruženje NGames.

## V1

- `pilot.txt`: bezopasan tekstualni marker verzije.
- `.cpanel.yml`: jedna deployment operacija; kreira isključivo direktorijum `$HOME/git-deployment-test` i isporučuje marker `pilot.txt` u njega.
- Putanja se određuje iz okruženja naloga; nema hardkodovanih privatnih putanja, kredencijala ili produkcionih podataka.
- Skripta odbija simboličke linkove na ciljnom direktorijumu i datoteci, koristi privremeni fajl u ciljnom direktorijumu, atomsku zamenu i proveru sadržaja. Predviđena je za Linux/GNU alate i Bash, pozvane kroz cPanel deployment, ne kroz korisnički Terminal.

## Test kroz cPanel

1. U Git Version Control kreirati klon ovog javnog repozitorijuma u `repositories/ngames-deployment-pilot`, izvan web-roota.
2. U Manage proveriti granu `main` i odobreni Git SHA.
3. U File Manager proveriti da je `git-deployment-test` u HOME direktorijumu slobodan ili namenski rezervisan za pilot, izvan svih document root direktorijuma.
4. U Pull or Deploy kliknuti **Deploy HEAD Commit**. Ne koristiti automatski deployment ili Cron.
5. U File Manager otvoriti `git-deployment-test/pilot.txt`. Očekivani sadržaj: `VERSION=V1` i `STATUS=READY`.
6. Zabeležiti rezultat i poslednji deployment SHA. Ponovno pokretanje iste verzije treba da ostavi isti sadržaj.

**STOP** ako putanja nije izolovana, SHA ne odgovara odobrenoj verziji, deployment prijavi grešku ili sadržaj nije očekivan. Ne koristiti pravi NGames repozitorijum kao deo pilota.

## Sledeće etape

V2, preuzimanje novog commita opcijom Update from Remote i rollback biće zasebni testovi, nakon potvrde V1. Nema izmena produkcije, baze, konfiguracija, Cron poslova niti pristupa tajnama.
