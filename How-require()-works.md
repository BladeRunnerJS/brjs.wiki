This wiki page is to talk about `require(<requirePath>)`, how they work and to give examples.

### Vendor libs (e.g. jQuery)
Say you have an application as follows:

```
apps/
| - testapp/
| - | - default-aspect/
| - | - | - index.html
| - | - | - src/testapp/App.js
| - | - | - src/testapp/subfolder/Util.js
| - | - libs/jquery/jQuery-2.0.0.js
```

If you wanted to include `jQuery-2.0.0.js` as a dependency:
`require('jquery');`
The important thing to note here is that the `foldername` of the jquery library is used as the parameter.

`require()` also supports relative paths. E.g. If App.js wanted to pull in Util.js:
`require('./subfolder/Util.js');`
The alternative would be to use an explicit require path:
`require('testapp/subfolder/Util.js');

### User Libraries
```
apps/
| - testapp/
| - | - default-aspect/
| - | - | - index.html
| - | - | - src/App.js
| - | - libs/
| - | - | - myLibrary/MyClassA.js
| - | - | - myLibrary/subfolder/
| - | - | - myLibrary/subfolder/MyClassB.js
| - | - | - br.manifest
```
By default, the requirePath for MyClassA.js would be `require('myLibrary/MyClassA');`
However, this can be manipulated by the requirePrefix.

The `br.manifest` has a config line for `requirePrefix`:
```
requirePrefix: myLibrary
```

We can edit the requirePrefix to manipulate how we require the library and it's classes by changing the above property. E.g. changing it to `requirePrefix: myCompanyName/myLibrary`

Then the require path for MyClassA changes to:
`require('myCompanyName/myLibrary/MyClassA')` 

The important thing to note is that this has not lead to any file structure changes on disk.

#### TODO: exports

