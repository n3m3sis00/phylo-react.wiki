Phylo-React is published on [npm](https://www.npmjs.com/) with my account (handle: **n3m3sis00**). 

* For releasing it again we can do a manual release or can also release it with the help of *github actions*

## Package Release

### Manual Release 

* For Manual Release you need to have *push access* to package repository
* If You have it, run following commands to release a new version:

```bash
npm login
yarn prebuild 
yarn prepare 
npm publish
```

### Using github action 

* Make a Pull Request to publish the branch
* If PR will get merge to the publish branch, than the package will automatically be deployed

### Demo And Docs Deployment

* Demo and docs are deployed on gh-pages using *github actions*
* Just make a PR to master branch with your changes and it will get automatically deployed
