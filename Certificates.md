## Obtaining and converting your certificate

The Swedish BankID API requires a bank-issued certificate to be verified during the TLS handshake in order to work. You should talk to your bank: there are a couple of hoops to jump through, where you have to explain what you want to use it for, etc. And there's a signing process. It'll take a few days. (Don't worry, you can still build out your implementation using a development certificate while you wait.) At the end of your little signing ordeal with the bank you'll be left with a certificate in .p12 format.

The p12 you get from the bank is a PKCS12 certificate, which is... kind of deprecated. OpenSSL doesn't support it anymore. So the first order of business is to convert it to X509, which has better support in Ruby and OpenSSL. The p12 certificate contains both the certificate and its key in the same file, but the X509 certificate splits those into two files. Run these two commands to obtain them:

```bash
# Export certificate
openssl pkcs12 -legacy -in my_certificate.p12 -clcerts -nokeys -out client_certificate.pem
# Export key
openssl pkcs12 -legacy -in my_certificate.p12 -clcerts -nocerts -out client_certificate.key
```

Use a strong password! Once you have the certificate and key, copy them to a directory in your app called `config/certs`. You also need an intermediate certificate, but don't worry about that—the Bankid gem ships with intermediate certifications for both production and development, builds your chain, and will update intermediates whenever new ones are released.

## Development mode

The gem looks for a certificate and a key in these default locations:

./config/certs/#{environment}_client_certificate.pem
./config/certs/#{environment}_client_certificate.key
If you're upgrading from 0.1.x and want to convert an existing p12 key, it's pretty straightforward:

That should hopefully get things running again.

This gem includes the issuer certificate as well: you'll find the development cert in (gem path)/config/development_bankid_certificate.pem and production (gem path)/config/production_bankid_certificate.pem). These are loaded unless you've provided your own in your app's config/certs path. Also included are the development p12 and pem/key files from [this page](https://www.bankid.com/en/utvecklare/guider/teknisk-integrationsguide/miljoer) so you can run with demo certificates in test and production.