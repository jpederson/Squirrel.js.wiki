### Getting Started with Squirrel.js

To get started, simply include the plugin after your jQuery library is loaded, and add a class of `squirrel` to your form. The plugin does its own bindings for that class, otherwise you can set it up to target your forms using the code below:

```js
$(".my-form").squirrel();
```

#### [View the Demo](http://squirreljs.com)

*****

### Plugin Options

There are currently only two options available in Squirrel.js.

```js
$(".my-form).squirrel({
  clear_on_submit: true,
  storage_key: "squirrel"
});
```

#### `clear_on_submit`

Boolean, set to `true` by default. Instructs the plugin whether or not to clear the sessionStore on submit. Useful if you're trying to have it remember form values from multiple pages, and then clear all at once on the final step.

#### `storage_key`

Defaults to `squirrel`. Used as the key for the sessionStorage item that's created to store all the values from all squirrel forms. Change this if you'd like to set the key to be something specific, or if by some awesome chance you already have a sessionStorage item called 'squirrel' (which, if that's the case, well done, I'm happy to get outta your namespace :smile:)

*****

### Contributing

Feel free to post an issue or submit a pull request if you find a bug or think things should be different. I'm very open to suggestions and contributions. :smile: 