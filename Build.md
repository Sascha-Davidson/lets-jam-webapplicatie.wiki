# Bulding phase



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

I can place this check in several places, such as on a separate page, under/next to the main content, in a dialog, etc. I chose to use a dialog. Unfortunately this is not accessible, a dialog depends on JavaScript. So I used a different way to make it accessible.

I place the content of my dialog somewhere else on the page and used javascript to create a dialog and put the content in it. If JavaScript is not enabled you can still find the form and if it is enabled you will get a nice dialog. Below I write what I do and how it works:

### how it works
I have 3 elements that I use to make it accessible, these are:
* dialog (create function)
* delete button (navigate/trigger dialog)
* dialog content (form/form container)

**OnMount** <br>
If you want to add custom JavaScript to the page in Sveltekit, you have to do it in an onmount. The onMount function schedules a callback to run as soon as the component has been mounted to the DOM.

**if dialog + const** <br>
I started with an if statement that was created to see if browsers accept the dialog. If so, perform the following functions and if not, do nothing. in this if statement I search for my elements (delete button and form/form container) or create my elements (create dialog).

**Dialog styling + append dialog and dialog content** <br>
the second thing i do is add a styling class to my dialog + tell it where to load it and what to load into it. My dialog is loaded into the body and my dialog loads into the form/form container. This means that I cannot style my dialog within the page it is in, this is something I did not count on and I have to look at where and how to style it. I chose to do the basic styling in the global CSS and leave the rest to the content.

**Link Button to form/dialog** <br>
I now create a second if statement that checks whether the "showDialogBtn" exists. I put this in an if statement in case I decide to get rid of the button. This button has a preventive default on it to stop normal behavior. Now that it's not going to search for the form on the page, I'll let it open the dialog.

**Close dialog** <br>
De dialog heeft ook een button nodig om het te sluiten. Ik gebruikt reusable button component voor all mijn buttons Ik moet even kijken hoe ik een hidden state er aan mee kan geven. Als javascript aan staat dan wordt het false en kan je de button zien. Daarnaast laat ik de knop  de dialog sluiten on klik.

* Javascript
```js
// OnMount
onMount(async () => {
		// if dialog + const
		if ('showModal' in document.createElement('dialog')) {
			const showDialogBtn = document.getElementById('Delete');
			const newDialog = document.createElement('dialog');
			const DeleteForm = document.getElementById('DeleteFormContainer');

			// Dialog styling + append dialog and dialog content
			newDialog.classList.add('custom-dialog');
			document.body.append(newDialog);
			newDialog.append(DeleteForm);

			// Link Button to form/dialog
			if (showDialogBtn) {
				showDialogBtn.addEventListener('click', (event) => {
					newDialog.showModal();
					event.preventDefault();
				});
			}
			
			// Close dialog
			closeBtn.hidden = false;
			closeBtn.addEventListener('click', () => {
				newDialog.close();
			});
		}
	});
```



## Mobile first layout - Statreader


### De vraag signaleren 
Vorige sprint is er tijdens de sprintreview besproken dat het wel interessant zou zijn voor de eindgebruiker, om het dashboard op een mobiele telefoon te kunnen gebruiken. Uiteraard hebben we onze handen opnieuw ineen geslagen om hiervoor een oplossing te verzinnen. Hiervoor is een design gemaakt die makkelijk door de eindgebruiker navigeerbaar zou zijn.

### Het knelpunt & de oplossingsrichting
Het desktop design is een grid waar alle secties op een bepaald vlak zitten. Voor mobiel zou dit niet werken, omdat het niet goed gebouwd was. Hiervoor moest de HTML en CSS iets anders opgebouwd worden. Zie [commit](47a5efa5588cde6921117b9dba74f00541c2a4c6) waar hier opnieuw structuur in is gebracht. Dit was een van de knelpunten van deze taak. Met custom properties is dit makkelijk opgelost.


```css
/*  Here is the default styling for the grid */
.page__content {
	--grid-columns: 1;
	display: grid;
	grid-template-columns: repeat(var(--grid-columns), minmax(0, 1fr));
	grid-template-areas:
		'statistics'
		'team_a'
		'team_b';
	flex: 1;
	gap: 1em;
	padding: 1rem;
	height: 100%;
}

/* Below is the media query with the altered --grid-columns variable */

@media only screen and (min-width: 48rem) {
	.page__content {
		--grid-columns: 3;
		grid-template-areas: 'team_a statistics team_b';
	}
}
```

Door het gebruiken van custom properties is het mogelijk om met enkele regels een gehele layout te veranderen, mits de HTML structuur goed is opgebouwd. Uiteindelijk is dit de juiste oplossing gecombineerd met het design. Op deze manier is het mogelijk voor de eindgebruiker om deze pagina op een kleiner scherm te bekijken.

## Complexer reusable components
> Work by Sascha

Ik heb van uits school geleerd hoe ik strings kan mee exporteren met een component. Wat ik nog niet wist is hoe ik meerdere stylen kan meegeven aan componenten. Doordat ik dot nog niet wist het ik als oplossing al gouw meerdere componenten gemaakt om dit op te lossen. Je kan een class exporteren en stylen op de plek waar je het wilt inporteren, dit is niet handig omdat de styling niet bij de component zit en ik de zelfde styling moet herhalen als ik de zelfd knop op meerdere plekken wil. Ook is het niet dry. 

Luuk heeft mij een techniek laten zien hoe ik dit wel op een goede manier doe. Binnen een component maak je meerdere classes aan, deze classes style je op de verschillende manieren dat je de component nodig heb / wilt gaan gebruiken. Bij het exporteren exporteer je de class en zet je het als primary (`class-string = ".primary"`). Op deze manier heeft de component altijd de primary styling en kan je de `class-string` aanpassen naar een andere klas als je een ander styling nodig hebt. Hieronder zie je mijn eerste voorbeeld hoe ik dit op een knop heb toegepast:

### reusable button components
```html
<script>
	export let ButtonType, ButtonText, Form, ID;
	export let severity = 'primary';
</script>

<button class={severity} id="{ID}" type={ButtonType} form={Form}>{ButtonText}</button>

<style>
	button {
		border-radius: 50rem;
		padding: 0.5rem 1.2rem;
		font-size: 1rem;
		font-family: var(--primary-font-family);
		height: fit-content;
		width: fit-content;
		cursor: pointer;


		background-color: var(--background-color);
		border: 3px solid var(--border-color);
		color: var(--tekst-color);

	}

	.primary {
		--background-color: hsl(161, 49%, 58%);
		--border-color: hsl(161, 49%, 58%);
		--tekst-color: white;

		box-shadow: var(--box-shadow);
	}

	.primary:is(:hover, :focus) {
		--background-color: hsl(161, 49%, 30%);
		--border-color: hsl(161, 49%, 30%);
	}

	.secondary {
		--background-color: white;
		--border-color: white;
		--tekst-color: white;
	}

	.ghost {
		--background-color: transparent;
		--border-color: hsl(161, 49%, 58%);
		--tekst-color: hsl(161, 49%, 58%);
	}

  .ghost:is(:hover, :focus) {
		--border-color: hsl(161, 49%, 30%);
		--tekst-color: hsl(161, 49%, 30%);
	}

  .warning {
		box-shadow: var(--box-shadow);

		--background-color: hsl(0, 46%, 58%);
		--border-color: hsl(0, 46%, 58%);
		--tekst-color: white;
	}

	.warning:is(:hover, :focus) {
		--background-color: hsl(0, 46%, 30%);
		--border-color: hsl(0, 46%, 30%);
	}
</style>
```

Ik heb hierboven de class `severity` op mijn button staan. Deze exporteer ik met de class primary, hierdoor gaat op alle pagina's een primary button te kommen staan als ik het niet verander. Ik kan op de plek waar ik de component inlaad de severity bij zeten en de styling veranderen naar bijvoorbeeld ghost om mijn ghost button te krijgen. Hiermee kan ik meerdere design maken en inladen welken ik nodig heb. 

### reusable components
deze techniek heb ik ook toegepast op mijn ander componenten zoals mijn inputs. In deze componenten heb ik al eerder bepaalde typing wille mee geven zoals hidden, value, placeholder of required, Dit lukte niet omdat ik op sommige plekken niet een required of hidden wilde gebruiken. Dit heb ik nu kunnen veranderen doordat ik ze als empty kan exporteren.

```js
<script>
	export let required ="";
	export let hidden ="";
	export let value ="";
	export let placeholder="";
</script>

  <input type=text placeholder="{placeholder}" Value="{Value}" required="{Required}" hidden="hidden"/>

```

