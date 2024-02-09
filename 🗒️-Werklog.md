# 📅 05-02-2023 | Invullen gegevens

Vandaag heb ik mijn gegevens ingevuld in de database [whois.fdnd.nl](https://whois.fdnd.nl) van de opleiding. Dit heb ik gedaan door middel van de uitleg en de powerpoint. Mijn ID is ```18```!

![image](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/3186fe80-b7e3-4927-a4d0-4922e29926e7)


# 📅 06-02-2023 | NodeJS, Visitekaartje importeren

Vandaag heb ik mijn code omgezet volgens de instructie. De ```head``` en ```foot``` staan nu apart van de ```index```.

Ik heb lang lopen stoeien om het path van de CSS goeed te krijgen, ik kreeg deze error:

![image](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/31c4e812-ea74-4a20-80b7-826644a9b4e4)

Uiteindelijk door veel verschillende paths te proberen is het gelukt!

# 📅 07-02-2023 | Schets nieuw visitekaartje

Vandaag heb ik een ontwerp gemaakt voor het nieuwe visitekaartje wat ik wil bouwen!

![Untitled_Artwork](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/0baf51bb-c48c-4646-b42b-02bee3a89317)

# 📅 07-02-2023 | Breakdown

Ik wil graag 2 kanten van het kaartje, die met een hover of met een knopje omdraaien. Er komen dus twee divs, die met een transform rotate omdraaien.

![Untitled_Artwork 2](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/186b9b79-a773-4e43-8869-374626983c2f)

# 📅 07-02-2023 | Bouwen V1 & V2

Vandaag heb ik het visitekaartje gebouwd, eerst een versie 1, die zag er zo uit:

![chrome_hR8sShPhY2](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/640f9b7a-7d00-423d-8f86-1093162c4dbd)

Echter kreeg ik me daarna toch een geweldig idee, dat ik de hele avond door heb gecode. Ik wilde namelijk de foto op de voorste card, veranderen door een video. Dit is gelukt!

![Feb-09-2024 09-33-40](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/8dc09135-dc74-4ed6-8c3f-d61b11c0f699)

Volgende issue die ik moet tackelen is dat de card op iPad en mobiel op gedraaid moet kunnen worden.

# 📅 08-02-2023 | Responsiveness

Ik ben er bijna drie uur mee bezig geweest, maar na 3 uur proberen is mijn website eindelijk ook werkend op mobiel. De manier hoe ik het had gebouwd was het eigenlijk al volledig responsive, alles bleef goed gecentreerd etc. Er moest alleen wat JavaScript aan te pas komen om de kaart terug te kunnen draaien op mobiel. 

```js
var cards = document.querySelectorAll('.main__card--positioning');

cards.forEach((card) => {
  card.addEventListener('click', function() {
    card.classList.toggle('main__card--flip');
  });
});
```

# 📅 08-02-2023 | Cyclic

In het begin toen ik mijn site live zette op Cyclic, werkte mijn video niet: ```500: internal server error```. Ik heb enorm hard geprobeerd met behulp van een tweede jaars om dit op te lossen, maar helaas in dit proces besloot Cyclic dat ik door hun free trial heen was.

Ik ben er ook achter gekomen dat ik het niet zo maar zelf kan hosten. Dit door het ```server.js``` bestand en ```node```. Uiteindelijk kwam een vriend van mij die bij een hosting bedrijf werkt to the rescue door mijn site te hosten op zijn VPS. Hier heb ik dan via een subdomein naartoe gelinkt. En daar werkte de video uiteindelijk wel! 🥳