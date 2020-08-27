You can contribute in three ways to the repository
* Package Development
* Application Development(see examples folder)
* Documentation and New Previews development using phylo-react

## Package Development
Phylo-react is a react component library, Here are the some step to follow for creating new component or changing existing one.

* All components resides in src/components folder
* Open a file(like Tree.js, MSAsvg.js, etc) or create new.
* Do changes that are required

### How to see what you are changing and what effect will have in browser
for that we uses storybook
* Run following commands
```bash
yarn 
yarn storybook
```

### Application Development 
Example folder contains a React application which was intended to serve as demo application but we are extending it to a full flagged Application for Phylogenetic analysis in browser.

* cd in to examples folder
* Do your changes
* Run following commands in examples folder itself for preview
```bash
yarn  
yarn start
```
### Documentation and Use cases of phylo-react
we uses storybook for documentation and component preview
just add you preview in src/stories folder with suffix .stories.js 