### Identity Verification Proofs

Each social media account that a user specifies must include both a username and a verification proof.

The data is structured like so:

<pre>{
    "type": "twitter",
    "username": "fredwilson",
    "proofUrl": "https://twitter.com/fredwilson/status/533040726146162689"
}</pre>

Note that in the case of this twitter proof, the proof object includes a url to a tweet that only the user could have produced.

In that tweet is a verification message that shows the user publicly proclaiming ownership of their openname username.

From this, we can conclude that the person in possession of the twitter account is in fact the same person as the person in possession of the openname username.

#### Verification Proof Messages

<pre>Verifying my digital passport. My username is +fredwilson.</pre>