# Uuden kielen lisääminen
1. Lisää uusi kieli käytössä olevien kielien listaan tiedostoon `config/application.rb`

   `config.i18n.available_locales = %w(en fi)`

2. Lisää uudelle kielelle uusi lokalisaatiotiedosto kansioon `config/locales/{kielitunnustunnus}.yml`
3. Kopioi jostain olemassa olevasta kielitiedosta sisältö, vaihda tunnus (esim englannissa alussa "en:") ja käännä tekstit uudelle kielelle.