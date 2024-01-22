# UltiTV - Commentary Tool Design

## Designs
> Work by Rosa & Ralph

Ralph and Rosa undertook the task of designing the UltiTV - Commentary Tool. As a team, we initiated the process by sketching a wireflow, which was then digitally translated into Figma. Ralph and Rosa continued the design process in Figma, closely aligning with the client's specifications.

Our initial focus was on creating a tournament, and soon we recognized the need to incorporate players and teams as well. We extensively designed these functionalities. Following this phase, we conducted a stand-up meeting with the team to articulate the design flow. The team embraced the design enthusiastically, approving our approach.

**Explore the flow of our design below:**

![Design 1](https://github.com/luukbrauckmann/fdnd-s14-l1/assets/112861375/52d707ef-622b-46d4-ae01-896dbdd090e5)

Subsequently, Ralph and Rosa directed their efforts towards developing the dashboard for a match. Here, we considered aspects such as the number of players, scoring, the teams playing against each other, and a scoreboard.

**Explore the dashboard design below:**

![Design 2](https://github.com/luukbrauckmann/fdnd-s14-l1/assets/112861375/9c108334-12c0-4e86-983e-1fe447a1d12e)

Next, we contemplated a user-friendly way to add points. Although our clients did this all on one screen, we decided to create a separate view. This makes it simpler and faster to assign points to teams.

**Explore the design for adding a point below:**

![Design 3](https://github.com/luukbrauckmann/fdnd-s14-l1/assets/112861375/656c6b43-8268-4ea5-888f-66746443a713)

## Prototype Animations
> Work by Sascha

I reviewed the design and made it interactive. This was done to facilitate sending a prototype to the customer. The hovers were created using variables, prototype animations, and smart animation—some of which are new techniques in Figma that are still in beta. This may cause some pages or hover elements to jump slightly (which we cannot control).

### All Variables
> Work by Sascha

![All Variables](https://github.com/luukbrauckmann/fdnd-s14-l1/assets/112861160/c3e3ce0b-e844-412c-9f26-2e0c36d19ecf)

To implement this new technology, I found it useful to arrange the existing design in a grid layout for consistent spacing and width. While doing this, I identified variations on some pages compared to others and adjusted them accordingly.

I also devised different names and club names. Now, we can adapt the design to fit these names or handle them differently, considering the names vary per club and player. 

![Player List](https://github.com/luukbrauckmann/fdnd-s14-l1/assets/112861160/36ff0240-3270-4c48-b33d-0e3963650712)
![Club List](https://github.com/luukbrauckmann/fdnd-s14-l1/assets/112861160/27cf9c58-e83c-4fdc-8cd8-a4bc77f62c7d)

You can view the live prototype [here](https://www.figma.com/proto/8ky1bKZd1AVCQKnPlJDUhL/ulti.tv?type=design&node-id=43-49309&t=2KQBgKXR1G7E4uzn-0&scaling=min-zoom&page-id=43%3A49308&starting-point-node-id=43%3A49309).

## Grid + layout.svelte
> Work by Sascha & Luuk

All pages have almost the same design, consistently featuring a two-column grid. Recognizing this, I shared it with the team. All pages have one main, and we placed the grid within this main. Consequently, we can edit the grid per page as needed.

Luuk added to this by suggesting that we let +layoute.svlete load a template from the library component. These libraries are created with the grid layout we need, and we can then import them per page. Below, you can see which templates we should create:

![Grid Templates](https://github.com/Siem-P/Sprint-17-back-to-static/assets/112861160/7503c6ce-64dd-45b1-838d-bdfca7dda0b3)

Some of these layouts are single-use, so we need to consider how crucial it is for them to become a component, such as the landing page.

### Consideration for Responsive Design
> Work by Rosa

Originally, the plan was to build the product only for tablet size. However, after discussions, it became apparent that some pages, like Statreading and Statkeeper, should also be usable on mobile. Implementing responsive design for these pages proved challenging due to the amount of data displayed. Nevertheless, I saw it as a challenge to create a mobile overview for the Statreading page.

### Desktop and Tablet Impression

Below is an impression of the dashboard on desktop and tablet sizes:

![Desktop and Tablet Impression](https://github.com/rosahoffer/lets-jam-webapplicatie/assets/112861375/b4cfb62d-cefd-4d8e-ba3a-b6db7b496b90)

### Mobile Design

For designing the mobile dashboard, I used a slider to divide the topics: match information, summaries, and statistics. Zero states were designed for each topic. See below:

![Mobile Design 1](https://github.com/rosahoffer/lets-jam-webapplicatie/assets/112861375/6e09e557-6107-481e-8feb-288807ef187c)

Then, I divided the match information into teams and players. On the summary page, I sketched a legend to explain the meaning of the colors. Below, goals, assists, blocks, and turnovers are displayed with a volume bar. I kept the statistics page similar to the original and added the "Add Points" button, leading to the scorekeeper page. Here is an impression of what I designed:

![Mobile Design 2](https://github.com/rosahoffer/lets-jam-webapplicatie/assets/112861375/5d4f6bce-a09a-43d4-bd64-d645a2cf2d0a)

If you want to take a look at the Figma file, click [here](https://www.figma.com/file/uojN8UrZNHsmxSg45CbTPa/Responsive-Dashboard-Ulti.TV?type=design&node-id=0%3A1&mode=design&t=oOj50TKJbhZWvdXx-1).

## Aangepast design create page's
> Work by Sascha

De opdracht gever had een ander idee/beeld op de flow van hoe onze website werkt. Hij ziet niet de noodzaak van de create player en create team, als het aan hem licht mag alles in de create tournament/create match. Ik heb daarom de design een beetje aangepast waarbij de flow anders is. Inplaats van dat je een team koppelt aan spelers of een speler koppelt aan een team laat ik alleen een team en speler aanmaken. Als ze gemaakt zijn bestaan ze en kunnen we ze koppelen wanneer een match word gemaakt. 

Door het op dit manier te maken is het duidelijke in de coden hoe het werkt en is de flow van een headless smc ook duidelijke om dit te maken. Hieronder zie je een figma link waarbij je de oude en nieuwe flow kan zien.

https://www.figma.com/proto/8ky1bKZd1AVCQKnPlJDUhL/ulti.tv?type=design&node-id=604-41052&t=mLJ1c72SvRV86HL8-0&scaling=scale-down&page-id=43%3A49308&starting-point-node-id=43%3A49309

Ik heb Ralph gevraagd of hij de nieuwe design wilde bekijken wat hij er van vind en of het toepasselijk is van de bestaande design.

![Frame 117 (2)](https://github.com/Sascha-davidson/lets-jam-webapplicatie/assets/112861160/95eca683-3038-43a6-954e-39d6af18ff1e)
