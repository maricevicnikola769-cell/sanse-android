# Šanse za pobedu: Android APK preko GitHuba

GitHub ovde sam pravi potpisan APK svaki put kad promeniš nešto u repozitorijumu ili klikneš **Run workflow**. APK otvara tvoju aplikaciju `https://sanse-13176.web.app` preko celog ekrana, bez adresne trake. Prijava Google nalogom radi normalno.

## 1. Napravi repozitorijum

1. Na GitHubu klikni **New repository**.
2. Ime: `sanse-android`. Izaberi **Private**.
3. Klikni **Create repository**.

## 2. Ubaci fajlove

1. Na stranici novog repozitorijuma klikni **uploading an existing file**.
2. Otvori raspakovani folder `sanse-android`, označi **sve** u njemu (Ctrl+A), uključujući folder `.github`, i prevuci u pregledač.
3. Klikni **Commit changes**.

> Proveri da se posle toga u repozitorijumu vidi folder `.github`. Ako ga nema, klikni **Add file → Create new file**, upiši ime `.github/workflows/napravi-apk.yml` i nalepi sadržaj tog fajla.

## 3. Dodaj ključ za potpisivanje (Secrets)

U repozitorijumu: **Settings → Secrets and variables → Actions → New repository secret**. Dodaj dva:

| Name | Secret (vrednost) |
|---|---|
| `KEYSTORE_BASE64` | ceo sadržaj fajla `KEYSTORE_BASE64.txt` (dugačak niz, kopiraj sve) |
| `KEYSTORE_PASSWORD` | sadržaj fajla `LOZINKA.txt` |

Fajlove `sanse.p12`, `KEYSTORE_BASE64.txt` i `LOZINKA.txt` **ne stavljaj u repozitorijum**. Sačuvaj ih na sigurnom (npr. na USB-u). Ako ih izgubiš, nove verzije neće moći da se instaliraju preko stare.

## 4. Napravi APK

1. Kartica **Actions → Napravi APK → Run workflow → Run workflow**.
2. Sačekaj 3 do 5 minuta, dok ne dobiješ zelenu kvačicu.
3. Na glavnoj strani repozitorijuma, desno, klikni **Releases** i preuzmi **Sanse.apk**.

## 5. Instaliraj na telefon

1. Na telefonu otvori GitHub (prijavljen) ili prebaci `Sanse.apk` na telefon.
2. Otvori fajl i dozvoli **Instaliraj iz nepoznatih izvora** kad pita.
3. Pojaviće se ikonica **Šanse**.

## Ažuriranja

- Promene u aplikaciji (procene, lige, dizajn) stižu **same**, jer APK učitava tvoj sajt. Za njih ne treba novi APK, dovoljno je pokrenuti **POSTAVI APLIKACIJU**.
- Novi APK treba samo ako se menja ikonica ili ime aplikacije.

## Ako nešto ne radi

| Problem | Rešenje |
|---|---|
| Actions pokazuje crveno: „Nedostaje secret KEYSTORE_BASE64“ | Ponovi korak 3; ime mora biti tačno `KEYSTORE_BASE64`. |
| Aplikacija prikazuje adresnu traku gore | U Firebase projektu mora postojati `public/.well-known/assetlinks.json` i ponovo pokreni POSTAVI APLIKACIJU. Posle toga obriši podatke aplikacije u Chrome-u ili je reinstaliraj. |
| Telefon kaže „Aplikacija nije instalirana“ | Deinstaliraj staru verziju pa instaliraj novu. |
