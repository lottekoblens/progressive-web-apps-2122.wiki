
## Exercises

### Week 1

#### Exercise 1: Refactor the WAFS App to a server side version with Node.js & Express

1. node.js geïnstalleerd
2. express geïnstalleerd
3. De server getest door te kijken of ik een Hello World pagina kreeg (dat werkte)
4. Het WAFS project in de public folder geplaatst
5. Het WAFS project gerendert met ``` app.use(express.static('public')); ```

#### Exercise 2: Tooling

1. Nodemon package opgezocht
2. Nodemon package geïnstalleerd
3. Script geschreven voor Nodemon:
``` 
"scripts": {
    "test": "test",
    "start": "nodemon index.js"
  }, 
  ```

### Week 2

#### Exercise 1: Convert your app into a Progressive Web App

Make an installable version of your app, making it feel more app-like.

1. Ik heb een manifest.json bestand toegevoegd in mijn public folder.

```json
{
    "name": "Foodchecker, check for allergies",
    "short_name": "Foodchecker",
    "theme_color": "#7ea76c",
    "background_color": "#7ea76c",
    "display": "standalone",
    "orientation": "portrait",

    "start_url": "/",
    "icons": [{
            "src": "/images/icon-72x72.png",
            "sizes": "72x72",
            "type": "image/png"
        },
        {
            "src": "/images/icon-384x384.png",
            "sizes": "384x384",
            "type": "image/png"
        }
    ]
}
```

#### Exercise 2: Implement a Service Worker

Consider how you want to implement the Service Worker in your OBA app. Create a job story for this. Make sure that you at least cache and serve a number of static assets with the Worker. Also provide feedback to the user about the online / offline state.

Ik geef de gebruiker een offline pagina waarop ik vertel dat er iets mis is met het internet en dat ze de pagina kunnen herladen of het over een paar minuten nog een keer kunnen proberen. Verder sla ik bepaalde pagina's op in de cache:

* Homepagina
* Zoekpagina
* Gezochte, gescande producten die in de database staan

### Week 3

#### Exercise 1: Optimize the performance (Critical Rendering Path) of your application

Ik ben verschillende dingen gaan optimatilezeren:

* Compression: ik heb de package compression geïnstalleerd en toegepast op mijn progressive web app
* Caching headers ingesteld: ik heb de caching headers ingesteld
```js
app.use(/.*-[0-9a-f]{10}\..*/, (req, res, next) => {
  res.setHeader('Cache-Control', 'max-age=31536000, immutable');
  next();
});
```
* Responsive images
```ejs
<img src=<%=product.image_url %> 
  srcset="
    <%= product.image_url %> 800w, 
    <%= product.image_small_url %> 400w, 
    <%= product.image_thumb_url %> 200w" 
alt="Product image">
```
* Aspect-ratio en width images: om de performance te verbeteren moest ik een width en height instellen voor de afbeeldingen. Ik heb de afbeelding op de product pagina dus een width gegeven en een aspect-ratio en de performance ging daardoor enorm omhoog.

Deze optimalisaties hebben er dus voor gezorgd dat de performance van de app verbetert is. 