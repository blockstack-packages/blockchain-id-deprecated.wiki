### Identity Verifications

You can verify another identity and link it to your digital passport by producing a message with that identity and making it publicly available.

##### Verification Message Format

<pre>Verifying I am +fredwilson on my digital passport.</pre>

### Social Media Account Verifications

![Account verifications diagram](https://s3.amazonaws.com/onename-docs/account-verifications.png)

Each social media account that a user specifies must include both a username and a verification proof.

In each social media proof, the proof object includes a url to a tweet that only the user could have produced.

In that tweet is a verification message that shows the user publicly proclaiming ownership of their username.

From this, we can conclude that the person in possession of the social media account is in fact the same person as the person in possession of the username.

### Domain Verifications

To verify a domain, link to your domain from your digital passport and include the verification message in either:

1. a TXT entry in your DNS records
1. a file in the root directory of your site

### Public Key Verifications

##### PGP Key Verifications

To verify a PGP key, sign the verification message with your PGP key and link to it from your digital passport.

##### Bitcoin Address Verifications

To verify a Bitcoin address key, sign the verification message with your Bitcoin address's public key and link to it from your digital passport.