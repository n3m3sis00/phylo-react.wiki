Phylo-React is published on npmjs.org on my account(n3m3sis00) to release it again we can do manual or using github action.

## Package Release

### Manual Release 
For Manual Release you need to have push access to package repository.
If You have then, run following command to release a new version
```bash
npm login
yarn prebuild 
yarn prepare 
npm publish
```

### Using github action 
* Make a Pull Request to publish branch
* If PR get merged to publish branch than package will automatically deployed

## Demo And Docs Deployment
* Demo and docs are deployed on gh-pages using github actions
* Just make a PR to master branch with your changes it will automatically deployed
