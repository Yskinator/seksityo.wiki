Mitä tarvitaan, jotta palvelin saadaan pyörimään?

## Environment variablet
Kenttien sisältöjä ei luonnollisesti laiteta julkiseen wikiin - jos et tiedä, kysy slackissä devaajilta.

Ruby minessa löytyvät Run -> Edit Configurations -> Development -> Environment variables alta
Herokussa Settings -> Config vars alta.
Tuotantopalvelimella ~/.bashrc, eteen "export ".
GMAIL_USERNAME=example@example.example
GMAIL_PASSWORD=examplepassword

Herokussa myös:
DATABASE_URL postgres://exampledatabase

Tuotantopalvelimella myös:
export PATH="$HOME/.rbenv/bin:$PATH"
eval "$(rbenv init -)"
export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"
export SECRET_KEY_BASE=mystinenkeyjokakailiittyycookiettenallekirjoittamiseen
export PATH="$HOME/bin:$PATH"
