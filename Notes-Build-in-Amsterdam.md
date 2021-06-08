Case Study Mammut Expedition Baikal 

50/50 man vrouw verhouding

2 vrouwelijke developers

Zij maken: Digital flagship stores

'Emotional Clicks', Zij geloven dat conversie wordt gedreven door emotie

Veel awwards gewonnen, 150+

- Strategie

    Gebruiker onderdeel maken van expeditie

    informeren over gebruikte producten

Content staat centraal

Challenges → 4 weken

Stack → Next.js | Contentful (headless CMS) | Vercel (deployment)

Nextjs is door vercel gemaakt. Dus goede combi.

Hybrid server side rendering + static site generator react

**Key principles:**

- Gebruik transform of opacity als het kan

GPU triggeren, transform-z(0)

- Vermijd layout trashing

Forced synchronous layout - DONT

Haal styling apart op, en pas apart aan.

vraag waardes alleen bij eerste render en resize op 

- Animeer met een Rafloop

window.requestAnimationFrame(callback)

- Stop alles wat buiten de view ligt

Intersection Observer API (Neemt asynchroon veranderingen aan)

Lazyloading media

Pauzeren videos

Pauzeren animaties

Verbergt fixed elementen

opacity 0 → visibility hidden kan websites fixen

[https://codesandbox.io/s/minor-dev-demo-right-5ugy9](https://codesandbox.io/s/minor-dev-demo-right-5ugy9)

Check Performance tab in inspect element voor animations]

Smooth scroll = not accessible.

Soms moet je een compromis maken ivm animaties.

Werken aan echte projecten

toonaangevende klanten

kans om afstudeerproject te doen

hecht team

Pie day, cocktail Friday & andere events

Jobs@buildinamsterdam.com (zelfs als er geen vacatures open staan.)

developers.google.com

html5rocks

devhints.io

gist

mozilla

codesandbox.