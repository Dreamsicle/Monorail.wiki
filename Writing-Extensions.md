### Getting Started

At their core, extensions are just modules loaded from the `extensions` directory that export an ExtensionFunc.

#### Breaking down the most important parts

These are usually all you need to build what you want. Let's go over them.

##### The body
```javascript
module.exports = function() {
  return [
    {
		/* we do stuff here */
      }
    }
  ]
}
```

This is basically the part that exposes your extension to Monorail. It simply exports your code as a function that the server calls when processing a request.

##### Priorities and `matchPath`es

###### Priorities

`priority: 'normal',`
Priorities are the definition of when and how in the process of rendering and serving a page an extension should be called at.

Extensions that have a priority of `late` are the last ones ran.

Extensions that have a priority of `normal` can only change content in a page after the main server has finished rendering it. 

Extensions that have a priority of `early` bypass all sanity checks like ensuring a page exists. These should only be used when defining a page. 

After defining these, the extension code should look like this:

```javascript
module.exports = function() {
  return [
    {
      priority: 'normal',

      /* more stuff to be put here later */
    }
  ]
}
```

###### Using `matchPath`

`matchPath` tells the server what pages to run your extension on. For most extensions, you'll want them to be run on all pages. To do this, we can simply set it to `matchPath: '/**' (`'/*'` doesn't include files in folders),`. If your extension is set to run early, you can render a page that doesn't exist. See the [randomnumber.js](https://github.com/racklab/Monorail/blob/devel/extensions/randomfile.js) included in the standard Monorail download for more on that. Because we're going over [datetime.js](https://github.com/racklab/Monorail/blob/devel/extensions/datetime.js), we use all pages for our `matchPath` and a normal priority.

```javascript
module.exports = function() {
  return [
    {
      priority: 'normal',
      matchPath: '/**',
      /* even more for later! */
    }
  ]
}
```

##### Actually doing something!

Okay, all the last parts were just setup. Here, we're actually going to modify our page!

Change your code to look similar to this:

```javascript
module.exports = function() {
  return [
    {
      priority: 'normal',
      matchPath: '/**',
      handle: function(res) {
        res.errCode = 200;
        /* soon */
      }
    }
  ]
}
```

What we just did was add a handler to actually execute the code for your extension and return it to the server.

Modify `res.errCode = 200;` to be any HTTP Status you want your extension to run on. I've set it to `200` because that's the "everything's a-ok!" status code. Now, after that little part, we can do the cool stuff. Because we're going through [datetime.js](https://github.com/racklab/Monorail/blob/devel/extensions/datetime.js), we don't need to do much, aside from replacing all instances of `%datetime%` in the document with the output of `new Date()`.

The variable that represents the page is `res.body`. Because of this, the line of code we need is this:

```javascript
res.body = res.body.replace('%datetime%', new Date())
```

And that finishes our extension. Our final code looks like this:

```javascript
module.exports = function() {
  return [
    {
      priority: 'normal',
      matchPath: '/**',
      handle: function(res) {
        res.errCode = 200;
        res.body = res.body.replace('%datetime%', new Date())
      }
    }
  ]
}
```

And what this accomplishes is changing every instance of `%datetime%` on any page to the local date and time on the server via `new Date()`.

Thanks for reading.