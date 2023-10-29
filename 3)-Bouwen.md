Ik heb een paar dingen die ik heb moeten veranderen deze sprint:
* ARIA labels voor progressbars
* Heading volgorde

# ARIA labels voor progressbars
De ARIA labels toevoegen voor de progressbars op de pagina was erg simpel. Ik gebruik het `<Progress />` element van Radix-UI, en dit kan een aria-label prop ontvangen. Hier kan ik simpelweg de label van de progressbar toewijzen.

In mijn code ziet dit er als volgt uit:

> **Before:**  
> _src/components/ProgressIndicators/ProgressBar.tsx - Line 13-15_

```jsx
<Progress.Root
  className="bg-blackA2 relative h-6 w-4/5 overflow-hidden rounded-full"
  style={}
```

> **After:**  
> _src/components/ProgressIndicators/ProgressBar.tsx - Line 13-16_

```jsx
<Progress.Root
  className="bg-blackA2 relative h-6 w-4/5 overflow-hidden rounded-full"
  aria-label={`${props.label} progressbar`}
  style={}
```

<img src="https://github.com/Robin1224/nextjs-crossmarx-accessible-website/assets/81151231/95a8c871-0157-435b-9f2e-3677609d027d" width="100%">


Ik gebruik in deze code een Template literal om iedere progressbar een uniek label te geven. Hierbij gebruik ik de prop Label, wat al doorgegeven werd aan iedere progressbar om de tekst boven de progressbar te renderen.

# Heading volgorde
Het veranderen van de heading volgorde bleek een hele simpele verandering te zijn. Uiteindelijk was de heading volgorde maar op 1 plek niet voldoende. Om dit te fixen heb ik een `<h3>` element op de homepagina veranderd naar een `<h2>` element. Deze heading zorgde eerst voor problemen, omdat ik dus een `<h1>` element op de pagina had, en vervolgens een `<h3>`, zonder eerst een `<h2>` element te gebruiken.

In mijn code ziet dit er als volgt uit:

> **Before:**  
> _src/components/PageComponents/HomePage/HomePage.tsx - Line 31-33_

```jsx
<section className="flex flex-col justify-center mx-2 pl-8 h-full w-1/2 rounded-lg bg-mauve2">
  <h3 className="text-2xl font-semibold mb-4">Progressie</h3>
  <ProgressBar label="Medewerkers" currentProgress={props.medewerkersProgress}/>
```

> **After:**  
> _src/components/PageComponents/HomePage/HomePage.tsx - Line 31-33_

```jsx
<section className="flex flex-col justify-center mx-2 pl-8 h-full w-1/2 rounded-lg bg-mauve2">
  <h2 className="text-2xl font-semibold mb-4">Progressie</h2>
  <ProgressBar label="Medewerkers" currentProgress={props.medewerkersProgress}/>
```

