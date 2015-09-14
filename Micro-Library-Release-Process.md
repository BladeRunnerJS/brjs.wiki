Releasing a new version of one of our micro-libraries (e.g. topiarist or emitr) is as easy as (assumes a _patch_ release in this example):

```bash
npm version patch
git push && git push --tags
npm publish
```

then going to Github and updating the release message.