# 📅 08-02-2023 | Cyclic

De website ging goed, alles werkte behalve dat de video niet in laadde. Ik heb lang getroubleshoot in de discord van FDND en met vrienden.

Ik had alles gechecked, paths, de video comprimeren, nog meer paths, een type toevoegen aan de source, niks werkte. Het laatste wat ik wilde proberen was de video inladen via een link, ik plaats van lokaal. 

```html
        <video class="main__card--backgroundvideo" autoplay loop muted poster>
          <source src="../assets/video-full.mp4" type="video/mp4">
        </video>
```

Toen werd ik onderbroken door Cyclic, ik had te veel gepushed dus ik was door mijn free trial heen. 

![MicrosoftTeams-image](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/17047d82-df1d-43b5-abe3-d43efb79700e)

Uiteindelijk heb ik de site live kunnen zetten met behulp van de VPS van een vriend. Hier werkte de video inderdaad wel met een link! Het is niet de meest nette oplossing, maar het heeft gewerkt en daar ben ik trots op.

```html
        <video class="main__card--backgroundvideo" autoplay loop muted poster>
          <source src="https://github.com/itsValyria/connect-your-tribe-profile-card/raw/main/public/assets/video-full.mp4" type="video/mp4">
        </video>
```