# Custom Properties
## Dry

Ik heb paar variabelen aangemaakt voor de meeste voorkomende kleuren, zie hieronder: <br>

**Code:**

```css
:root {
--font: 'Montserrat';
--geel: #f4eb34;
--lightGroen: #72A7A5;
--white: white;
--black: black;
}
```

## Leesbaarheid

Ik heb wat tekst in mijn code geschreven om een stukje duidelijker te maken voor wat deze code is bedoeld. 

** Css Code:**

```css
   /*--------------------INDEX-PAGINA----------------------- */

 /*---- Die terug BUTTON ----*/
.homepage{
  margin-left: 2rem;
  margin-top: 1.5rem;
  color: var(--black);
  font-size: 14px;
}

.homepagina{
  text-decoration: none;
  font-weight: 600;
}

a.homepagina{
  color: var(--black);
}

a:hover{
  color: var(--lightGroen);
}

/*---- Deze is voor Proces en Agenda pages ----*/

.homepage2{
  margin-left: 2rem;
  margin-top: 1.5rem;
  color: black;
  font-size: 14px;
}

a:hover{
  color: var(--lightGroen);
}

```

## Media Queries

Ik heb wat @media queries gebruikt in het bouwen van mijn website. In mijn code-voorbeeld, heb ik media queries gebruikt om de footer en de navbar te laten verdwijnen als je scherm kleiner wordt, voor nu heb ik de navbar nog niet nodig dus dit was mijn oplossing. <br>
Je kan ook zien dat ik mediaqueries gebruik om mijn pagina responsive te maken, ik zie ook dat ik niet genoeg tekst in mijn code heb staan om mijn code duidelijker te maken, dat ga ik nog doen. 

**code:**

```css

   /*------ Navbar -------- */

@media only screen and (max-width: 1024px) {
  header nav{
    display: none;
  }
  nav ul {
    display: flex;
    margin:  0;
    padding: 0;
    width: 30px;
  }
  header nav ul li{
    margin-left: 0;
  }
  footer.social{
    display: none;
    
  }
  div.box4{
    display: none;
  }
}
@media only screen and (max-width: 700px) {
  body{
    margin: 0;
    padding: 0;
  }
}

@media only screen and (max-width: 500px) {
   .advies{
     justify-items: center;
     justify-content: center;
    }
 }
```
