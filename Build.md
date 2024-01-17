# Inhoudsopgave

[Kopnaam](./'Kopnaam')

## Projectstructuur - Bouwfase

Wij werken met:

**Feature Branches:** Een nieuwe branch met een goed naam voor elke taak waar jij aan werkt.

**Pull Requests:** Als je klaar bent met een taak, laat je die door een teamgenoot controleren voor de request afgerond wordt.


### Progressive Enhancements

#### PE - Statreader page - Mobile first view switcher

Voor het maken van een mobile first view is er een functionaliteit nodig om van views te wisselen. Deze views zijn te toggelen via <a> elementen doormiddel van de URL. 

Hiervoor heb ik een `<nav>` aangemaakt waar een `<ul>` leeft met een paar `<li>`. In de `<li>` zitten dan `<a>` elementen die het volgende doen.

Hier staat een dynamisch stuk code die kijkt op welke tab (of `<a>` element) gedrukt wordt. Dan wordt de onderstaande functie afgevuurd. Deze returned de conditie die waar is.

```svelte
    <li><a href="#info" class:active={$page.url.hash === '#info'}>Info</a></li>
    <li><a href="#resume"class:active={$page.url.hash === '#resume'}>Resume</a></li>
    <li><a href="#statistics" class:active={$page.url.hash === '#statistics'}>Statistics</a></li>
```


```svelte
const isActiveTab = (tab) => {
        return $page.url.hash === tab || $page.url.hash == '';
    }
```

Zodra er op een link gedrukt wordt dan wordt de functie afgevuurd en checkt dan of de `tab` gelijk is aan de `$page.url.hash`. Zo ja, dan wordt de `<section>` waar deze conditie aan voldoet zichtbaar en zullen de `<sections>` die hier niet aan voldoen niet zichtbaar worden.

```svelte
    {#if isActiveTab("#statistics") }
```
 
De **Progressive Enhancement** hier is wanneer JavaScript uit staat, of het niet doet, alle `<sections>` zichtbaar zijn voor de gebruiker. Op het mobile-first design zullen deze dan onder elkaar tevoorschijn komen.
