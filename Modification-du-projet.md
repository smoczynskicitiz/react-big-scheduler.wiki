https://www.npmjs.com/package/react-big-scheduler-smoczynski

Info : https://hackernoon.com/publish-your-own-npm-package-946b19df577e

- Editer les fichiers dans le projet react-big-scheduler
- dans react-big-scheduler : `npm run-script build`
- copier coller le dossier lib dans react-big-scheduler-smoczynski
- toujours dans react-big-scheduler-smoczynski, mettre à jour la version dans package.json
- toujours dans react-big-scheduler-smoczynski, `npm publish`
- dans citiz.webapp : mettre à jour la version de react-big-scheduler-smoczynski dans package.json puis `npm install`