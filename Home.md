**.circleci/config.yml**
=> 

CircleCI automatically runs your build and test processes whenever you commit code, and then displays the build status in your GitHub branch.

CircleCI makes it easy to set up your environment to meet your testing needs. Create a config.yml in your project’s root directory and CircleCI will read it each time it runs a build.

Don’t be left in the dark. 

Communicate build statuses with the tools your teams already use such as Slack, HipChat, IRC, and email.

In this project,Communicate with slack tool with ./bin/deploy.sh

**.github/ISSUE_TEMPLATE/default.md**

- describe the type of creating issue 

**.github/ISSUE_TEMPLATE/detailed.md**

- describe the points of creating issue with detail including estimate(SP)
- describe the type of creating Pull Request

**.storybook/config.js**
Storybook is a user interface development environment and playground for UI components. The tool enables developers to create components independently and showcase components interactively in an isolated development environment.
Storybook runs outside of the main app so users can develop UI components in isolation without worrying about app specific dependencies and requirements.

**bin/deploy.sh**

describe the about of deploy url which is occuring in slack app.

**bin/slack_deployed.sh**
- communicate with slack app and describe the text which can see in #alte-meister-notify channel

**dist/fonts**


**dist/img/icons**
-vue icon

**adapters**
- connect with API graphql endpoint,query and mutation

**assets**
- set the images which is use in project

**components**
- create the vue component file

**entities**
- convert the data to json 

**services**
- connect with API,sending data to API and getting response from API

**stores**
- create Vuex store (State,Getters,Mutations and Actions)

**usecases**
- create functions which get the prameters from vue components and go to the service file

**views**
- admin
- create vue file for admin

**App.vue**
This is typically the root of your application defined in Vue Component file format. 
It's usually something that defines the template for your page:
Using double brackets, we'll render message in app. In the <script> tag,
 we'll link the data and the DOM. We create a new Vue.

**main.js**
In main.js, we're bringing in Vue and rendering the App to our app div in index.html.
registerServiceWorker.js

**router.js**
create routes using vue router 

**stories**
**tests**
**.env**
**.env.development**
**.env.local.development**
**.env.production**
**.env.staging**
**.gitignore**


**index.html**
We can just create a basic HTML file and add a link to a Vue CDN in the head,
and create a <div> with an id of app.
