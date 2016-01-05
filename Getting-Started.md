[[Home]]
## Project Structure
A typical project structure:
- **/my-super-awesome-app** - *application root folder*
  - **/app** - *holds all application specific code*
    - **/controllers**
    - **/models**
    - **/policies**
    - **/routes**
    - **/services**
    - routes.js
  - **/config** - *application/hook configuration*
    - connections.js - *define connection configuration*
    - hooks.js - *define which hooks to load and in what order to run them*
  - **/hooks** - *define any project specific hooks*
  - index.js


Next, create a new app and start it:
```javascript
// in /index.js

var Microservice = require('restify-microservice'),
    microservice = new Microservice();

microservice.start(function(err) {
    if (err) {
        microservice.log('error', err);
    } else {
        microservice.log('info', 'microservice started successfully');
    }
});
```
    