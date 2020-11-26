**If there is not a padlock icon in the address bar or the address does not start with `https://github.com/`, then this document could have been tampered with in-transit. Please verify that your browser securely accessed this document before using the hashes below.**

## How to verify a TenFourFox package

If you are downloading TenFourFox on a hostile or insecure network where data could be tampered with, or just want to make sure it downloaded correctly before filing a trouble ticket, you can certify your download with the hashes below.

To check the hash for your file, download it from SourceForge, but do not decompress it. Start `Terminal.app` (located in the `Utilities` folder within the `/Applications` folder). At the prompt, type (but do not press RETURN yet):

    openssl dgst -ripemd160 

_Type a single space after the text above._ Then, drag the `.zip` file you downloaded into the Terminal window. Its path will be added to the command. Press RETURN in the Terminal window. You should see a result like this:

    RIPEMD160(TenFourFox7450-31.2.0.app.zip)= e6637dff473f68d2b4a4b6b920c70183d8658dea

Verify it in the table below (make sure you are looking at the right version and filename). If this matches, you can be very confident that your browser was downloaded correctly and was not tampered with during transit. You can continue with decompressing and installing it at this point.

Only the last two major versions are displayed. You should always use the most current version if you are in a security-sensitive situation.

## Stable release hashes

### [TenFourFox FPR29](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes29)

<pre>
RIPEMD160(TenFourFoxDebug-FPR29.app.zip)= 8dcca7f7e5215c9397343863cb4e4d2c784b7455
RIPEMD160(TenFourFoxG3-FPR29.app.zip)= e5d595afaaa3c6ddc1461d7055378b521e51bbf9
RIPEMD160(TenFourFox7400-FPR29.app.zip)= 190921e1387110dc66d163759f463d446d159adb
RIPEMD160(TenFourFox7450-FPR29.app.zip)= 5dd57a4b2621815d06c734464ccd8d189d1d8ec1
RIPEMD160(TenFourFoxG5-FPR29.app.zip)= 8f01c116ea0e9c467db413f9c78f7b83f7bda638
</pre>

### [TenFourFox FPR28](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes28)

<pre>
RIPEMD160(TenFourFoxDebug-FPR28.app.zip)= 5b86bee0960ca17597b2886c46797a015a17b709
RIPEMD160(TenFourFoxG3-FPR28.app.zip)= 6aa0dc4ba2211b6087bc3ee08b2984373bbab938
RIPEMD160(TenFourFox7400-FPR28.app.zip)= d304bd96dd46c3a29bd4be39395b278b5635cbd2
RIPEMD160(TenFourFox7450-FPR28.app.zip)= 9a84481ed6718a1ce61f25acc86d04ed14430e7b
RIPEMD160(TenFourFoxG5-FPR28.app.zip)= 7d9c2f01a4572135b0d5057db5a98b77f577b25e
</pre>

## Unstable release hashes

### [TenFourFox FPR30b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes30)

<pre>
RIPEMD160(TenFourFoxDebug-FPR30b1.app.zip)= 6c8ca6fddb31206dd2367d2dc3ac6be5b103a3e6
RIPEMD160(TenFourFoxG3-FPR30b1.app.zip)= 70bdb878e06636a72510e253cac8d30b6ff27757
RIPEMD160(TenFourFox7400-FPR30b1.app.zip)= 735ed710a25e7fef1068f5588b609d98c4d6e641
RIPEMD160(TenFourFox7450-FPR30b1.app.zip)= 8311a0b56b25c8de33a11a85160e5367a1b3a756
RIPEMD160(TenFourFoxG5-FPR30b1.app.zip)= 289a14417f2227adbedece20da1c09bf7d57579f
</pre>

### [TenFourFox FPR29b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes29)

<pre>
RIPEMD160(TenFourFoxDebug-FPR29b1.app.zip)= 90f5528c1ed04c7ee3334ca04555f9ee64ea766c
RIPEMD160(TenFourFoxG3-FPR29b1.app.zip)= 0b5dc0ed56268e88e75d927460a23afac5dd5ec0
RIPEMD160(TenFourFox7400-FPR29b1.app.zip)= f8ca0d9e7455a88e5f5555a042e215cc170b8f32
RIPEMD160(TenFourFox7450-FPR29b1.app.zip)= 0ea8925d2f5aa8d0228010b7bbdd91f0d65ecc13
RIPEMD160(TenFourFoxG5-FPR29b1.app.zip)= 1cf0154f931be0b76554ba0fdd25f05ca1907830
</pre>
