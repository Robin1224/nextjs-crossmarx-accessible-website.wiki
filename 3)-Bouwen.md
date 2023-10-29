Ik heb een aantal dingen die ik heb moeten veranderen deze sprint.
* ARIA labels voor progressbars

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

