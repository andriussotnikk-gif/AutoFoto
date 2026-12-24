# AutoFoto – Android prototipas

Šis projektas yra pirmasis prototipas: kamera, ML Kit teksto atpažinimas, numerio patvirtinimas, numerio aplanko paieška / sukūrimas ir nuotraukų įkėlimas į Google Drive.

## Svarbu prieš paleidžiant

Programėlė dar nėra paruošta diegti į darbinius telefonus. Reikia vieną kartą sukonfigūruoti Google Cloud projektą ir Android OAuth klientą.

1. Atidarykite https://console.cloud.google.com/
2. Sukurkite Google Cloud projektą.
3. Įjunkite **Google Drive API**.
4. Sutvarkykite OAuth consent screen / Google Auth Platform.
5. Sukurkite OAuth Client ID tipo **Android** su:
   - package name: `lt.autofoto.app`
   - SHA-1 sertifikato piršto atspaudu iš Android Studio / Gradle.
6. Įsitikinkite, kad Google paskyra, kuri bus naudojama telefone, turi redagavimo teises į bendrą Drive aplanką.
7. Atidarykite projektą Android Studio, palaukite Gradle Sync ir paleiskite į Android telefoną.

## Kaip veikia

- Pirmiausia nufotografuojamas valstybinis numeris.
- ML Kit OCR pasiūlo tekstą; darbuotojas privalo patikrinti / pataisyti numerį.
- Patvirtinus numerį fotografuojamos automobilio nuotraukos.
- Paspaudus „Baigti“, programėlė paprašo Google Drive prieigos.
- Ji ieško numerio aplanko nurodytame pagrindiniame aplanke; jei neranda – sukuria.
- Visos nuotraukos įkeliamos į tą numerio aplanką.

## Drive aplankas

Pagrindinio aplanko ID jau įrašytas į `MainActivity.kt`:
`1UELU2wotmvlKDODHaUKIkz2Lw_I9vFDX`

## Dabartinio prototipo ribos

- Nuotraukos laikomos programėlės laikinoje saugykloje iki įkėlimo; pašalinus programėlę arba išvalius jos duomenis jos gali dingti.
- Dar nėra patikimos foninės eilės / automatinio pakartotinio įkėlimo po ryšio dingimo.
- Kol kas nėra darbuotojų profilių, kategorijų ar nuotraukų trynimo.
- OCR nėra valstybinio numerio specializuotas ANPR: būtinas žmogaus patvirtinimas.
- OAuth ir Drive prieigos veikimą būtina patikrinti realiame įmonės Google paskyros / bendrinamo aplanko nustatyme.

## Privatumas

Automobilių numeriai ir kėbulo nuotraukos gali būti susieti su klientais. Prieigą prie Drive aplanko suteikite tik darbuotojams, kuriems jos reikia. Įmonė turėtų nustatyti saugojimo terminą ir darbuotojų naudojimo taisykles.
