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

```svelte
    <li><a href="#info" class:active={$page.url.hash === '#info'}>Info</a></li>
    <li><a href="#resume"class:active={$page.url.hash === '#resume'}>Resume</a></li>
    <li><a href="#statistics" class:active={$page.url.hash === '#statistics'}>Statistics</a></li>
```

Zodra er op een link gedrukt wordt dan wordt de functie afgevuurd en checkt dan of de `tab` gelijk is aan de `$page.url.hash`. Zo ja, dan wordt de `<section>` waar deze conditie aan voldoet zichtbaar en zullen de `<sections>` die hier niet aan voldoen niet zichtbaar worden.

```svelte
const isActiveTab = (tab) => {
        return $page.url.hash === tab || $page.url.hash == '';
    }
```

Als een tab gelijk is aan een van de opties dan zal deze sectie zichtbaar worden.

```svelte
    {#if isActiveTab("#statistics") }
```
 
De **Progressive Enhancement** hier is wanneer JavaScript uit staat, of het niet doet, alle `<sections>` zichtbaar zijn voor de gebruiker. Op het mobile-first design zullen deze dan onder elkaar tevoorschijn komen.

## Progresive inhanced dialog
> Work by Sascha

![image](https://github.com/Sascha-davidson/lets-jam-webapplicatie/assets/112861160/5897365e-1c07-47cc-9fa5-f4b0a2ea452e)

I wanted to add an extra step to check if the user really wants to delete a player or team. Suppose you accidentally click on the delete button and it is immediately deleted, which is annoying if this was not the intention. That's why I chose to add a check.

I can place this check in several places, such as on a separate page, under/next to the main content, in a dialogue, etc. I chose to use a dialogue. This is just not accessible, a dialogue depends on JavaScript. So I used a different way to make it accessible.

I place the content of my dialogue somewhere else on the page and used javascript to create a dialogue and put the content in it. If JavaScript is not enabled you can still find the form and if it is enabled you will get a nice dialog. Below you can see how I did it:
