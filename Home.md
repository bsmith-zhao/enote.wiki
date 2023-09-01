Encrypt Note

This app use AEAD(Authenticated Encryption with Associated Data) cipher to encrypt RTF(Rich Text Format) text, you can use it to keep your secret information in multi-media way, that include text, image, audio, video ... etc, everything that RTF can contain.

The encrypt file include 3 parts:

1, file header "$enote%"

2, encrypt meta in json

3, encrypt data in binary

The encrypt work flow is following:

1, password ==key gens==> pwd key

2, pwd key  ==key derives==> data keys

3, optional, use gzip to compress data, this is useful when RTF contain many images or videos

4, divide data into fix-length blocks, use data keys to encrypt each block

Everything in this app is open, so don't need to worry back-doors or other security issues.