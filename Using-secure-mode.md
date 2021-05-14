Secure mode requires a valid SSL certificate, which can be provided by [Let's Encrypt](https://letsencrypt.org/). Other methods of creating / using certificates and also renewing existing Let's Encrypt certificates is up to the end-user.

1. Generate certificate using Certbot (https://certbot.eff.org/instructions)

    - `sudo certbot certonly --standalone --preferred-challenges http -d example.com`
1. Convert the Certbot artifacts to JavaKeyStore (JKS) 
    - `openssl pkcs12 -export -in fullchain.pem -inkey privkey.pem -out certificate.p12 -password pass:PASSWORD`
    - `keytool -importkeystore -srckeystore certificate.p12 -srcstoretype pkcs12 -srcstorepass PASSWORD -destkeystore keystore.jks -deststoretype jks -deststorepass PASSWORD`