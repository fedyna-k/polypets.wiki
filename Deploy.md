*This wiki page will guide you through the entire deployment process. It will **not** guide you through the installation process.*

---

## 🏗️ Prerequisites

You'll first need to [install the project](Installation).

## 🔒 Getting the certificates

We recommand using the [EFF's Certbot](https://certbot.eff.org/) to get your certificates.

This free and well-documented tool will guide you through the creation of LetsEncrypt validated certificates.

It took us about 5 minutes to get our certificates.

## 🔧 Configuring the certificates

In the decrypted `.env` file, you'll find two environment variables:
```env
CA_PRIVATE_KEY=path/to/privkey.pem
CA_CERTIFICATE=path/to/cert.pem
```
You'll need to set them to your environment private key and certificate paths.

## 🏃 Running the app

If you followed all previous steps, running the following command should start the app:
```sh
npm start
```
Now you can connect to the app through HTTPS.