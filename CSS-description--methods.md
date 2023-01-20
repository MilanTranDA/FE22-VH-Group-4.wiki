# Beskrivning om css
 Detta är en CSS-stilmall som definierar olika färggradsvariabler och anger deras värden baserat på ett ljust eller mörkt temaval. Det definierar också enkel styling för element som kroppen och formuläret, samt specifika stilar för element med klasser som "Container" och "weatherIcon". Det innehåller också styling för ett "preloader"-element. Stilmallen använder CSS-variabler och mediafrågorna '@media (prefers-color-scheme: light)' och '@media (prefers-color-scheme: dark)' för att ändra värdena på färggradsvariablerna baserat på användarens föredragna färgsättning. Detta gör det enkelt att växla mellan ett ljust och ett mörkt tema.


## Methods

```css
.Container{
    display: grid;
}

.Container{
    display: flex;
}

```

Vi har använt oss av display flex och display grid för att sätta positionen för den information vi har erhållit från API:et.
detta är då mer på första sidan resten av hemsidan ligger då i flex.

## Responsive 
```
@media (min-width: 768px) {

    
}
```
Denna hemsida är också responsiv, eftersom vi har lagt till olika breakpoints för att den ska passa för båda desktop och mobila enheter.
 
# Navbar
### Method
```css
.navbar{
    display: flex;
}
```
- För att skapa ett navbar använde vi oss av flex-box då skulle det varit enklare för oss att kunna separera på ett jämn yta vid navbars containers.
```css
 .sidebar {
        position: fixed;
        background: var(--bg-color);
        height: 100%;
        width: 35%;
        left: -50%;
        transition: 0.3s;
        z-index: 999999;
    }

    .hamburger-button{
        background-color: var(--bg-color);
        margin: 0.5rem 1rem;
        border: 0;
    }

    .bar1,
    .bar2,
    .bar3 {
        width: 30px;
        height: 5px;
        background-color: var(--text-color);
        margin: 6px 0;
        transition: 0.4s;
    }
```

- Vid mobilversionens navbar skapade vi ett hamburgare ikon då när man trycker ska det komma ett sidebar, då ser man att den kommer från vänstra sidan när man trycker på hamburger-button. Det funkar genom att ha ett addeventlistener på våran js.
### Logo
````css
    .navbar-brand {
        display: flex;
        align-items: center;
        text-decoration: none;
    }
````
![](https://github.com/MilanTranDA/FE22-VH-Group-4/blob/main/images/sun.svg)WeatherFeather
- Våran logo är ett sol + WeatherFeather själva namnet var Leons ide och alla tyckte om det så vi behöll namnet och själva ikonen är ju på grund av vi är ett väderapp och sol ikon skulle passat bra med vår namn. Vi har använt även här flex box för att kunna separera dem samt kunna kontrollera vart själva namnet skulle ligga och i detta fallet är det center.
# Footer
### Socials
![](https://github.com/MilanTranDA/FE22-VH-Group-4/blob/main/images/icons8-github.svg), ![](https://github.com/MilanTranDA/FE22-VH-Group-4/blob/main/images/icons8-instagram.svg), ![](https://github.com/MilanTranDA/FE22-VH-Group-4/blob/main/images/icons8-twitter.svg)

- Alla ikoner har laddats ner ifrån https://icons8.com/icons/set/svg
då vi kunde justera färgens ikoner beroende användarens inställningar om det är dark mode eller light mode.
På mobilversionen skall alla footer information ligga på vänstra sidan och när man lägger ett media breakpoint vid 750px+ då ändras det till PC version 
och alla Platforms skiftas till högra sidan. 


# Effects
### Preloader
![](https://github.com/MilanTranDA/FE22-VH-Group-4/blob/main/images/TO33YAU.gif)
- Preloader skapades genom att skapa ett html div och sedan lägger in ett img element då vi la in ett gif samt vi la in css så att det täcker hela skärmen och javascript för att kunna performa en gång och sedan det försvinner tills man antingen trycker på Home på navbaren eller själva våran logon.


### Hover Effect
![](https://github.com/MilanTranDA/FE22-VH-Group-4/blob/main/images/9v6HGcO.gif)
- På hover effekten använde av oss shadow-box då det skulle komma ut som ett skugga när man hovrar med musen över själva navigations navbar vid PC mode.
Samtidig så kommer det ett underline på texten på navbaren och försvinner samtidigt så fort musen har tagits bort då man kan se på detta gifen på hur det fungerar.
