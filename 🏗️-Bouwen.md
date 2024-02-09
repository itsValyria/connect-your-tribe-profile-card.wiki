# 📅 07-02-2023 | Bouw visitekaartje V2

Vandaag ben ik gaan bouwen aan het visitekaartje. Uiteindelijk was dit het eindresultaat:

![chrome_hR8sShPhY2](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/4853992c-4348-4a18-9dbc-4ca04d3a33cd)

### Code flip cards
Bij het maken van de flip cards heb ik als bron [een voorbeeld](https://www.w3schools.com/howto/howto_css_flip_card.asp) bekeken, MAAAR, ik heb alle code zelf geschreven, niks gekopieerd en dit alleen gebruikt als een soort uitgangpunt.

Ik heb gebruik gemaakt van 2 ```<div>``` elementen, een front en een back, die een ```transform: rotateY(180deg)``` doen bij een hover (PC) of een click (Tel & Tab). Zo simpel eigenlijk, maar het werkt perfect.

# 📅 08-02-2023 | Bouw visitekaartje V3

Ik kwam me toch ineens op een super leuk idee, hoe cool zou het zijn als ik een video als achtergrond kon doen? Ik was er van overtuigd dat dit heel lastig zou zijn of dat het me niet zou lukken. Het tegendeel. In een minuut of 10 had ik het voor elkaar. Ik ben super trots op mezelf, en het eindrestultaat is SUPER COOL!:

![Feb-09-2024 09-33-40](https://github.com/itsValyria/connect-your-tribe-profile-card/assets/76444716/6d9cd499-ec7e-4f85-9b04-b6eb34897000)

### Code Video
Door gebruik te maken van een ```z-index: -1``` komt de video op de achtergrond te staan. Vervolgens heb ik een lichte gradient aan de onderkant eroverheen geplaatst zodat de tekst makkelijker te lezen is. Zo gedraagt de video zich echt als achtergrond.

```html
        <video class="main__card--backgroundvideo" autoplay loop muted poster>
          <source src="https://github.com/itsValyria/connect-your-tribe-profile-card/raw/main/public/assets/video-full.mp4" type="video/mp4">
        </video>
```

```css
.main__card--backgroundvideo {
  width: 25em;
  height: 35em;
  object-fit: cover;
  border-radius: 12px;
  z-index: -1;
  position: fixed;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
}
```