## Obtaining and converting your certificate

The Swedish BankID API requires a bank-issued certificate to be verified during the TLS handshake in order to work. You should talk to your bank: there are a couple of hoops to jump through, where you have to explain what you want to use it for, etc. And there's a signing process. It'll take a few days. (Don't worry, you can still build out your implementation using a development certificate while you wait.) At the end of your little signing ordeal with the bank you'll be left with a certificate in .p12 format.

The p12 you get from the bank is a PKCS12 certificate, which is... kind of deprecated. OpenSSL doesn't support it anymore. So the first order of business is to convert it to X509, which has better support in Ruby and OpenSSL. The p12 certificate contains both the certificate and its key in the same file, but the X509 certificate splits those into two files. Run these two commands to obtain them:

```bash
# Export certificate
openssl pkcs12 -legacy -in my_certificate.p12 -clcerts -nokeys -out client_certificate.pem
# Export key
openssl pkcs12 -legacy -in my_certificate.p12 -clcerts -nocerts -out client_certificate.key
```

Use a strong password! Once you have the certificate and key, copy them to a directory in your app called `config/certs`. You also need an [intermediate certificate](https://www.bankid.com/en/utvecklare/guider/teknisk-integrationsguide/miljoer), but don't worry about that—the Bankid gem ships with intermediate certifications for both production and development, builds your chain, and will update intermediates whenever new ones are released.

## Development mode

In dev mode, or if you don't have a production certificate yet, you can use the development/testing ones. They ship with the gem. In order to use these certificates, put this in your `development.rb`:

```ruby
config.bankid.environment = :development
config.bankid.cert_password = "qwerty123"
```

(That password looks bogus but it's actually important: that's the one they use for the cert so don't change it.)

These certificates won't accept your real BankID, though! In order to verify yourself you'll have to switch your BankID client software to test mode and obtain a fake BankID from the test bank, as documented [here](https://www.bankid.com/en/utvecklare/test/skaffa-testbankid). It's kind of a hassle since you can't dual-wield a real BankID and a fake one, so ideally you should have a dedicated device for testing.