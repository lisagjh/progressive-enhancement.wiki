**Maak het pleasurable**

Voor sprint 11 is het het interessantst om componenten uit je ontwerp voor de leertaak in sprint 11 te gebruiken. Je mag ook componenten uit bovenstaande lijst gebruiken. Het is een individuele opdracht - dus elke teamlid werkt eigen componenten uit (of maakt een substantieel andere uitwerking van dezelfde component).

Ieder teamlid werkt minimaal 2 componenten uit.


### Bronnen

1. [micro interaction examples](https://userpilot.com/blog/micro-interaction-examples/)
2. [Micro-Interactions: a designer’s superpower](https://uxdesign.cc/micro-interactions-a-superpower-of-successful-design-ef7706154934)


## menu

#### 1. Component beschrijving

een menu word gebruikt om door de website heen te navigeren.

dit menu ```<nav>``` element met een ```<ul>``` en ```<li>``` elementen, met daarin een ```<a>``` .

#### 2. Schets

ERROR: schets is not available.

#### 3. Laag 1: core functionality in HTML

```html
<nav class="menu">
            <ul class="menu-list">
                <li class="home">
                    <a href="/index.html">
                        <img src="/assets/svg/house.svg" alt="img">
                        Home
                    </a>
                </li>
                <li class="lessons">
                    <a href="#">
                        <img src="/assets/svg/lessons.svg" alt="img">
                        Lessons
                    </a>
                </li>
                <li class="playlists">
                    <a href="#">
                        <img src="/assets/svg/playlists.svg" alt="img">
                        Playlists
                    </a>
                </li>
                <li class="stories">
                    <a href="#">
                        <img src="/assets/svg/headphone.svg" alt="img">
                        Stories
                    </a>
                </li>
                <li class="profile">
                    <a href="#">
                        <img src="/assets/svg/profile.svg" alt="img">
                        Profile
                    </a>
                </li>
            </ul>
        </nav>
```

#### 4. Test HTML in browsers

werkt goed. mooi man.

#### 5. Laag 2: CSS

```css
nav {
  position: fixed;
  top: 0px;
  transition: all 0.3s ease-in-out;
}

nav ul {
  display: flex;
  flex-direction: row;
  width: 100vw;
}

nav li {
  display: grid;
  place-items: center;
  width: 100%;
  height: 105px;
  list-style: none;
  padding-top: var(--space-small);
  transition: all 0.3s ease-in;
}

nav a {
  color: var(--black);
  font-size: 0.9rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-decoration: none;
  transition: all 0.2s ease-in-out;
}

nav a:visited {
  color: var(--black);
}

nav img {
  width: 45px;
  height: 45px;
  margin-bottom: var(--half);
}
```

#### 6. Test deze enhanced versie op verschillende browsers en devices

wauwie

#### 7. Laag 3: meer CSS! JS! @supports!

```css
nav {
  display: none;
}

@media (prefers-reduced-motion: no-preference) {
.hamburger rect {
  transition: all 0.25s ease-in-out;
}

svg .rect-one {
  transform-origin: right;
}

svg .rect-three {
  transform-origin: left;
}

.cross .rect-one {
  transform: rotate(-45deg);
  translate: 5px -20px;
}

.cross .rect-three {
  transform: rotate(45deg);
  translate: 35px -55px;
}

.cross .rect-two {
  opacity: 0;
  translate: -200px;
}
.move-btn {
  translate: 0 110px;
}}
```

```js
const menuBtn = document.querySelector(".menu-btn");
const nav = document.querySelector("nav");
const menuSpan = document.querySelector(".menu-span")
const sluitSpan = document.querySelector(".sluit-span")

menuBtn.addEventListener("click", function () {
  nav.classList.toggle("show");
  menuBtn.classList.toggle("move-btn");
  menuBtn.classList.toggle("cross");
});

// close menu when clicked outside of it
document.onclick = function (e) {
  if (!menuBtn.contains(e.target) && !nav.contains(e.target)) {
    nav.classList.remove("show");
    menuBtn.classList.remove("move-btn");
    menuBtn.classList.remove("cross");
  }
};
```

#### 8. Test enhancedere versie again

zo pleasurable

#### 9. Documenteren maar!

yeah

***


## Form

#### 1. Component beschrijving

een formulier word gebruikt om gegevens op te slaan en/of te verzenden.

#### 2. Schets

ERROR: schets is not available.

#### 3. Laag 1: core functionality in HTML

```html
<h1>Maak een nieuw account aan:</h1>
        <form action="/form-succes.html">
            <fieldset>
                <legend>Gebruikers gegevens</legend>

                <label for="email">Email</label>
                <input id="email" type="email" required>

                <label for="name">Naam</label>
                <input type="text" id="name" required>
            </fieldset>

            <fieldset id="passwords">
                <legend>Stel wachtwoord in</legend>
                <label for="password">Wachtwoord</label>
                <input type="password" id="password" name="password" required>

                <label for="repeat-password">Herhaal wachtwoord</label>
                <input type="password" id="repeat-password" name="repeat-password" required>
            </fieldset>

            <button type="submit">Maak account</button>
        </form>
```

#### 4. Test HTML in browsers

werkt goed B)

#### 5. Laag 2: CSS


```css

/** legend in de fieldset styling **/

fieldset {
  position: relative;
  padding-block-start: calc(var(--reg) + 1.5lh);
}

legend {
  position: absolute;
  top

form:invalid button {
  background-color: var(--grey);
  cursor: not-allowed;
}
```

#### 6. Test deze enhanced versie op verschillende browsers en devices

#### 7. Laag 3: meer CSS! JS! @supports!


#### 8. Test enhancedere versie again

#### 9. Documenteren maar!