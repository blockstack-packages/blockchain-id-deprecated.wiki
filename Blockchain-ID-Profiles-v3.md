```json
{
    "@type": "Person",
    "name": "Ryan Shea",
    "givenName": "Ryan",
    "familyName": "Shea",
    "description": "Co-founder of Onename",
    "account": [{
        "@type": "Account",
        "service": "twitter",
        "username": "ryaneshea"
    }, {
        "@type": "Account",
        "service": "facebook",
        "username": "ryaneshea"
    }, {
        "@type": "Account",
        "service": "github",
        "username": "shea256"
    }, {
        "@type": "Account",
        "service": "linkedin",
        "username": "ryaneshea"
    }, {
        "@type": "Account",
        "service": "skype",
        "username": "ryaneshea"
    }],
    "website": [{
        "@type": "WebSite",
        "url": "http://shea.io"
    }],
    "image": [{
        "@type": "ImageObject",
        "name": "avatar",
        "contentUrl": "https://s3.amazonaws.com/kd4/ryan"
    }, {
        "@type": "ImageObject",
        "name": "background",
        "contentUrl": "https://s3.amazonaws.com/dx3/ryan"
    }],
    "payment": [{
        "@type": "PaymentMethod",
        "method": ["cryptocurrency", "bitcoin", "standard"],
        "address": "1EEwLZVZMc2EhMf3LXDARbp4mA3qAwhBxu"
    }, {
        "@type": "PaymentMethod",
        "method": ["cryptocurrency", "bitcoin", "bip32-derivation"],
        "publicKeychain": "xpub661MyMwAqRbcFQVrQr4Q4kPjaP4JjWaf39fBVKjPdK6oGBayE46GAmKzo5UDPQdLSM9DufZiP8eauy56XNuHicBySvZp7J5wsyQVpi2axzZ"
    }]
}
```

```json
{
    "@type": "Person",
    "birthDate": "1990-01-01",
    "address": {
        "@type": "PostalAddress",
        "streetAddress": "70 E 12th St",
        "addressLocality": "New York, NY",
        "postalCode": "10003",
        "addressCountry": "United States"
    },
    "email": "ryan@shea.io",
    "taxID": "000-00-0000"
}
```

```
{
    "@type": "Person",
    "knows": [{
        "@type": "Person",
        "url": "id://muneeb.person"
    }]
}
```