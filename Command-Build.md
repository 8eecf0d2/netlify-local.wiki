The **build** command will parse a `netlify.toml` and then attempt to execute the `build.command` property.

By parsing the `netlify.toml` file the **build** command is able to evaluate which environment variables should be set and will prepend them to the command.

### Usage
Typically you can run the **build** command without any arguments and it should be able to operate correctly.
```bash
netlify-local build
```

To configure the **build** command you can use the following relevant [options](https://github.com/8eecf0d2/netlify-local/wiki/Options).

 - [`--netlify`](https://github.com/8eecf0d2/netlify-local/wiki/Options#netlify)
 - [`--webpack`](https://github.com/8eecf0d2/netlify-local/wiki/Options#webpack-config)
 - [`--context`](https://github.com/8eecf0d2/netlify-local/wiki/Options#context)

### Future
In the _distant_ future it would be great to spin up a VM with Netlify's build image locally and execute commands within that context as [suggested by](https://github.com/8eecf0d2/netlify-local/issues/30) [**@jayvdb**](https://github.com/jayvdb).