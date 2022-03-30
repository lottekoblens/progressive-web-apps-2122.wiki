
## Exercises

### Week 1

#### Exercise 1

1. Installed node.js
2. Installed express
3. Tested server by getting Hello world on page
4. Putting WAFS project in public folder
5. Rendering WAFS project with ``` app.use(express.static('public')); ```

#### Exercise 2

1. Searching for nodemon package 
2. Installing nodemon
3. Write script for nodemon:
``` "scripts": {
    "test": "test",
    "start": "nodemon index.js"
  }, 
  ```

### Week 2

#### Exercise 1: Convert your app into a Progressive Web App

Make an installable version of your app, making it feel more app-like.

1. I made the manifest.json file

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