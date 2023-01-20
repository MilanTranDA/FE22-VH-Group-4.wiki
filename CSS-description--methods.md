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
 

