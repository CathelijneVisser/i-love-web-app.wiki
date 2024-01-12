## Analyseren
Ik heb gekozen voor astro als framework omdat ik een blog wil maken en astro lijkt daar een goede opzet voor te hebben. Ook heb ik goede dingen gehoord over astro tijdens de presentaties aan het eind van sprint 15. Astro is speciaal gemaakt voor websites die veel content gaan hebben zoals bijvoorbeeld blogs, portofolio's en marketing sites. Astro legt veel focus op ervoor zorgen dat deze websites snel en effiecent zijn. Hierdoor is er meteen een goede performance. Astro maakt gebruik van server side rendering waardoor het simpel blijft en de performance optimaal is. 

Ik heb als CMS voor contentfull gekozen omdat er een goede [guide vanuit Astro is](https://docs.astro.build/en/guides/cms/contentful/).

## Ontwerpen

<img src="https://github.com/CathelijneVisser/i-love-web-app/assets/112855711/3823ce3c-7ce9-49de-9a45-e1bae280ae39" alt="">

Ik heb een breakdown schets gemaakt voor de detail pagina's.
Ik heb achteraf tijdens het coderen besloten om het menu weg te halen en in plaats  daarvan ook een overzichts pagina te maken.

<img src="https://github.com/CathelijneVisser/i-love-web-app/assets/112855711/3d8dad64-f084-4e6c-a727-7af40c718c48" alt="" />

Ik heb van een color picker gebruik gemaakt om de kleuren voor de site te kiezen.



## Bouwen

Eerst heb ik een astro project aangemaakt met
```js
npm create astro@latest
```

Ik heb voor de blog opzet gekozen. En ik moest mijn node versie updaten.

Daarna kon ik de live server starten met

```js
npm run dev
```

Ik heb geprobeert contentfull maar ik kom er niet uit hoe ik het moet koppelen. Dus ik heb besloten om wegens tijd een ander CMS te gebruiken.
Ik heb hierna meerdere CMSen geprobert maar het lukt nergens dus toen heb ik gekozen om het met hygraoh te doen omdat ik daar al ervaring mee heb.

Ik heb ervoor gekozen om voor nu te focussen op het bouwen en astro beter leren kennen en daarna nog een poging te doen om een cms te koppelen. 

Ik heb de about me pagina verwijderd want die heb ik niet nodig.

Ik heb de home pagina layout verandert en de code die er al was semanieser gemaakt. 

Ik heb de blog post layouts aangepast zodat het mobile first staat en die heb ik responsive proberen te maken maar daar liep ik vast want ik kan een slot niet stylen maar de slot haalt markdown data op dus dat kan ik ook niet helemaal stylen geloof ik.

Ik heb besloten dat ik geen cms nodig heb omdat er al een markdown versie is met alleen de data in astro en omdat ik zelf de persoon ben die de blogs typt en ik mijn code begrijp en kan aanpassen.


## Integren

Ik probeer mijn site live te zetten in vercel. 

<img src="https://github.com/CathelijneVisser/i-love-web-app/assets/112855711/94b3c19c-34fa-49c4-ab5b-eee7fddfd9fb" alt="" />

Eerst kreeg ik een error dat mijn site niet gebouwd kon worden omdat hij het build command niet herkende. Dit heb ik op gelost door in de instellingen de subdirectory intevullen omdat ik alles nog in een mapje heb staan binnen mijn project.



<img src="https://github.com/CathelijneVisser/i-love-web-app/assets/112855711/0ecb5593-47d3-49c8-bf28-2402d634db72" alt="" />

Daarna kreeg ik een error voor mijnn node modules. Maar bovven de error staat een andere error met mijn site description. Daarmee heb ik eerder tijdens het bouwen al een error gehad maar ik heb die nog niet door gepushed.

Ik heb een adaptor voor astro voor vercel gevonden die ik geinstaleerd heb.
```js
npx astro add vercel
```
Daarna had ik door de adaptor problemen met de post.render die heb ik verholpen door de render aan te passen,

```js
const posts = await getCollection('blog');
type Props = CollectionEntry<'blog'>;

const { slug } = Astro.params;
const post = posts.find((page) => page.slug === slug);
if (!post) return Astro.redirect("/404");
const { Content } = await post.render();
```

## Testen

<img src="https://github.com/CathelijneVisser/i-love-web-app/assets/112855711/64e37bc4-a726-476f-9ca5-820b63800ba2" alt="">

Ik heb een lighthouse test gedaan op accessibility, performance en best practices. Daar kwamen de scores 100, 99 en 100 uit.

Ik heb door mijn site heen getapt en ik kon overal waar ik op kan klikken ook met het toetsenbord komen en je komt nergens vast te zitten.

## Bronnen
https://docs.astro.build/en/guides/deploy/
https://docs.astro.build/en/guides/cms/contentful/
https://docs.astro.build/en/install/auto/
https://docs.astro.build/en/core-concepts/project-structure/
https://docs.astro.build/en/guides/cms/strapi/
https://docs.astro.build/en/core-concepts/routing/
https://docs.astro.build/en/reference/api-reference/