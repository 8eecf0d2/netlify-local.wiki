To configure how the **netlify-local serve** command will operate you can specify options within the `netlify.toml` file using the `plugins.local` namespace, or alternatively, you can set these options via command line arguments. Additionally command line arguments will override `netlify.toml` options.

## Example

The following example describes how you could configure **netlify-local** using command line arguments or `netlify.toml` to the same effect.

```sh
netlify-local serve --netlify netlify.toml --webpack webpack.config.js --static false --certificates private/certs --port 3000
```

```toml
[plugins.local.webpack]
  config = "webpack.config.js"
[plugins.local.server]
  static = false
  lambda = true
  certificates = "private/certs"
  port = 3000
```

### **netlify** 
##### `-n --netlify`
###### `string` `default: netlify.toml`
If for some odd reason you'd like to specify a `netlify.toml` configuration which isn't located in the same relative directory or has a different name you can specify it with this option.

For obvious reasons it is redundant to specify the relative path to the `netlify.toml` from within the `netlify.toml`.

### **config** 
##### `plugins.webpack.config` `-w --webpack`
###### `string` `default: undefined`
Allows you to specify a webpack configuration file and process your files using a [Webpack compiler](https://webpack.js.org/api/node/#watching).

_There are no plans to support additional build tools._

### **static router** 
##### `plugins.server.static` `-s --static`
###### `boolean` `default: true`
Allows you to toggle the **static router** from being initialized.

### **lambda router** 
##### `plugins.server.lambda` `-l --lambda`
###### `boolean` `default: true`
Allows you to toggle the **lambda router** from being initialized.

### **port** 
##### `plugins.server.port` `-p --port`
###### `number` `default: 9000`
Allows you to set the port which the server should bind on.

### **certificates** 
##### `plugins.server.certificates` `--certificates`
###### `string` `default: undefined`
Allows you to enable https support, the value should be a relative path to a directory containing a **private key file** named `key.pem` and **certificate file** named `cert.pem`.

If you're not sure how to create certificates for local development you can use the one-liner below to create a directory named `private/certs` and generate them - optionally you can save and run this as an npm script.

```sh
mkdir -p private/certs && openssl req -x509 -sha256 -nodes -newkey rsa:2048 -days 365 -keyout private/certs/key.pem -out private/certs/cert.pem -subj '/CN=localhost' &> /dev/null
```
