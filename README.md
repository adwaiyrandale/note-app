# Note App

A small React app for writing, searching, and deleting text notes. Notes are limited to 240 characters and saved in the current browser. There is a light/dark toggle, but no account, backend, or sync between devices.

## Run locally

With Node.js and npm installed, run from the repository root:

```sh
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

If `npm start` fails with `ERR_OSSL_EVP_UNSUPPORTED` on Node.js with OpenSSL 3, the locked Webpack 4.44.2 needs the legacy provider. In a POSIX-compatible shell, retry with this temporary workaround for the start command only:

```sh
NODE_OPTIONS=--openssl-legacy-provider npm start
```
