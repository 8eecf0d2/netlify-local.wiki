The **serve** command will parse a `netlify.toml` and then emulate different parts of the Netlify ecosystem based on whats required.

Currently supported Netlify features:

 - [Static Router](https://www.netlify.com/docs/continuous-deployment/)
 - [Functions](https://www.netlify.com/features/functions/)
 - [Redirects](https://www.netlify.com/docs/netlify-toml-reference/#redirects)
 - [Headers](https://www.netlify.com/docs/netlify-toml-reference/#headers)


### Usage
Typically you can run the **serve** command without any arguments and it should be able to operate correctly.
```bash
netlify-local serve
```

To configure the **serve** command you can use the following relevant [options](https://github.com/8eecf0d2/netlify-local/wiki/Options).

 - [`--netlify`](https://github.com/8eecf0d2/netlify-local/wiki/Options#netlify)
 - [`--webpack`](https://github.com/8eecf0d2/netlify-local/wiki/Options#webpack-config)
 - [`--hmr`](https://github.com/8eecf0d2/netlify-local/wiki/Options#webpack-hmr)
 - [`--context`](https://github.com/8eecf0d2/netlify-local/wiki/Options#context)
 - [`--static`](https://github.com/8eecf0d2/netlify-local/wiki/Options#static-router)
 - [`--lambda`](https://github.com/8eecf0d2/netlify-local/wiki/Options#lambda-router)
 - [`--port`](https://github.com/8eecf0d2/netlify-local/wiki/Options#port)
 - [`--certificates`](https://github.com/8eecf0d2/netlify-local/wiki/Options#certificates)