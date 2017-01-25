# Teknologia
Ruby on Rails, HTML/vanilla js, Travis, rspec, capybara, simplecov

# Huomioita
Kälin oltava ehdottoman yksinkertainen.

Alkunäkymä
Tarvittavia tietoja käyttäjältä, ainakin:

* Tunnistettava nimi/nimimerkki
* Yhteyshenkilön numero
* Aikamäärä hälytykseen
* Aloitusaika (nappi)

Statusnäkymä

* Aika, jolloin automaattinen hälytys lähetetään
* Nappula, josta pakottaa viestin lähetyksen
* Nappula, josta kuitata hälytys pois

* Keksi, joka tallentaa valinnat (tai localstorage)

# Viestit

* Kuittauksesta ei viestiä
* Ajan loppumisesta lähtee varoitusviesti ("Soita ja varmista..")
* Pakotetusta hälytyksestä hälytyviesti ("Tilanne päällä")


# Muita huomioita

* Viestejä lähetettävä mahdollisimman vähän, jotta tietoa jää laitteisiin mahdollisimman vähän
* Tiedot poistettava kannasta tapahtumien jälkeen
* Eri käyttöliittymiä erikokoisille laitteille


# Koodauskäytäntöjä

* Testejä mahdollisimman paljon, heti kun mahdollista
* Pyritään koodaamaan yhtä aikaa samassa tilassa
* Pariohjelmointi?
* Dev-branch erillään, masterissa ainoastaan tuotantokelpoista koodia
* Erillisiä ominaisuusbrancheja tarvittaessa
* git pull -r, rebasee ilman mergeä
* Commit messaget englanniksi, riittävä kuvaus. Kokonaisia lauseita. "Added a button to the front page."
* Branchista toiseen pull requestien avulla. Feature branch suljetaan pull requestin jälkeen.

# "Vastuu"henkilöt

* Git "auktoriteetti": Ville-Matti
* Projektisihteeri: Hilla
* Asiakastapaamisen pj: Tuomo
* Asiakastapaamisen sihteeri: Ilari


# Dokumentaatio

* Product backlog: [Trellossa](https://trello.com/b/D8Ie2cXg/seksityo)
* RDoc
* Kaaviot, luonnokset, asiakastapaamisten muistiot: [Google drive](https://drive.google.com/open?id=0B65IWFF6F5DSenhqLVlPc3hCNXM)


# Asiakkaalta kysyttävää

* Miten suuri painoarvo tietosuojalla
* Miten muotoillaan viestit (hädän taso, paljastumisen ehkäisy yms)
* Mitä teknologiaa käytössä Keniassa
* Maksaako nettiyhteys/SMS
* Kuinka kauan tapahtuma kestää
* SMS budjetti
* Tietoturva
* Nimi
