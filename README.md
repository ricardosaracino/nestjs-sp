# nestjs-sp

Example NestJS service provider that uses Passport for SAML 2.0 single sign-on and logout with OpenAM.

## Quick start

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000/) for the login page or browse the routes in [Swagger UI](http://localhost:3000/api). Signing in requires a test OpenAM identity provider (IdP).

## Connect OpenAM

1. Set `entryPoint` to the IdP's single sign-on URL and `logoutUrl` to its single logout URL. Use the HTTP-Redirect endpoints from your IdP's metadata in the [Passport SAML configuration](src/auth/passport-saml.conf.ts).
2. In a copy of [saml-signed.xml](metadata/saml-signed.xml), change the service provider's `entityID` from `nestjs-sp-signed-0090` to `nestjs-sp-signed-0070` to match the app's default `issuer`. If you use [saml.xml](metadata/saml.xml), its `entityID` starts as `nestjs-sp-0001` and needs the same change.
3. In OpenAM, import the edited XML as a remote service provider and add it to the same circle of trust as the hosted IdP. [AM federation guide](https://docs.pingidentity.com/pingam/7.2/saml2-guide/saml2-providers-and-cots.html)

Both metadata templates include these local callbacks. The assertion consumer service URL must match `callbackUrl` in the app.

| Service | SAML binding | URL |
| --- | --- | --- |
| Assertion consumer service | HTTP-POST | `http://localhost:3000/auth/login/callback` |
| Single logout service | HTTP-Redirect (GET) | `http://localhost:3000/auth/logout/callback` |

The bundled private key in `cert/privatekey.pem` is a public test fixture. Its matching certificate is in `saml-signed.xml`. Use disposable test keys because the app logs the private key at startup.

## Try the login flow

Restart the app with `npm start` after changing its SAML configuration.

1. Open [/auth/login](http://localhost:3000/auth/login) and sign in at OpenAM. Your browser posts OpenAM's SAML response to the login callback, where the app creates a Passport session.
2. In the same browser, view the SAML profile for your session at [/auth/user](http://localhost:3000/auth/user).
3. Start logout at [/auth/logout](http://localhost:3000/auth/logout). OpenAM redirects the browser to the logout callback, where Passport signs you out locally.

## License

[MIT License](LICENSE)
