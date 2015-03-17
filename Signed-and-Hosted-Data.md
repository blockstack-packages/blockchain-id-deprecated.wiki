The traditional way to associate information with an identity is to put the raw user data in the key-value store in the blockchain, like so:

```
{
  "name": "Satoshi Nakamoto"
}
```

However, an alternate method is to include a list of name servers that are able to return the user data, and then make sure that the data returned is signed by the owning public key:

```
{
  "nameservers": [
     "172.8.0.1:5000/satoshi",
     "172.8.0.9:9000/satoshi"
  ]
}
```

Where the data is formatted like so:

```
$ curl 172.8.0.1:5000/satoshi
Message:
{
   "profile: {
      "name": "Satoshi Nakamoto"
   },
   "previous": "cd372fb85148700fa88095e3492d3f9f5beb43e555e5ff26d95f5a6adc36f8e6"
}
Signature:
HNGhFYwjtfdU4TTAT3+xIYaXmQvmjezks/zH9HETThqL8lZ5RwMBKMst6ThrurEn6J/IzUypfMrDWiw5whjFjfo=
```

As you can see, the data returned includes a message and a signature. The message includes the profile of the user, as well as the hash of the previously signed message.