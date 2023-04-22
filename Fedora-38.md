# Build notes on Fedora 38

Buildroot version: 2023.02

If you are building on Fedora 38, adjust (host) nodejs package version to 16.20.0.

Edit file buildroot/package/nodejs/nodejs.mk and change:

`NODEJS_VERSION = 16.20.0`

Update buildroot/package/nodejs/nodejs.hash with new values as well:

```
# From https://nodejs.org/dist/v16.20.0/SHASUMS256.txt
sha256  e0990f992234e40a51fe11f92c3816c93a77e1b081145d3dd762cd1026345349  node-v16.20.0.tar.xz

# Hash for license file
sha256  ba325815d3df8819bebaf37cad67d6e1f82271e1e4a1189b53abd28e261977d6  LICENSE
```

