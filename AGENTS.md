# Kaastööreeglid

## Issue'd ja vastuvõtukriteeriumid

- Enne muudatuse alustamist loo GitHubi issue. Issue kirjeldab üht kasutajale nähtavat eesmärki.
- Lisa issue'le konkreetsed, kontrollitavad vastuvõtukriteeriumid. Eelista Given/When/Then vormi ning kirjelda ka sisendi piire ja veajuhtumeid.
- Kontrolli enne issue loomist nii GitHubi avatud kui suletud issue'sid ning seotud koodi, et vältida duplikaate. Kui sarnane töö on juba olemas, täienda seda.

## Pealkirjad ja veateated

- Kirjuta issue pealkiri Connextra vormis: `As a <kasutaja>, I want <võimalus>, so that <kasu>.`
- Kasutajale nähtav veateade sõnastab olukorra kasutaja vaatenurgast Connextra vormis ning annab vea põhjuse ja järgmise tegevuse: `As a <kasutaja>, I want <vea selgitus ja tegevus>, so that <saaksin jätkata>.` Hoia juhis lühike ja ära kuva tehnilist stack trace'i.

## Tööharud ja ühendamine

- Ära tee töömuudatusi otse `main`-harus. Loo issue'ga seotud eraldi haru, näiteks `feature/<issue-number>-<lyhikirjeldus>` või `fix/<issue-number>-<lyhikirjeldus>`.
- Hoia muudatused issue ulatuses ja kontrolli enne commit'i diff üle.
- Pärast kasutaja selgesõnalist kinnitust ühenda töö `main`-i ühe commit'ina, push'i `main` GitHubi, sulge seotud issue ning kustuta tööharu nii lokaalselt kui ka GitHubist.
- Enne kinnitust ära ühenda `main`-i, push'i `main`-i, sulge issue't ega kustuta tööharu.
