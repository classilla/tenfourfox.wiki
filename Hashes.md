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

### [TenFourFox FPR28](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes28)

<pre>
RIPEMD160(TenFourFoxDebug-FPR28.app.zip)= 5b86bee0960ca17597b2886c46797a015a17b709
RIPEMD160(TenFourFoxG3-FPR28.app.zip)= 6aa0dc4ba2211b6087bc3ee08b2984373bbab938
RIPEMD160(TenFourFox7400-FPR28.app.zip)= d304bd96dd46c3a29bd4be39395b278b5635cbd2
RIPEMD160(TenFourFox7450-FPR28.app.zip)= 9a84481ed6718a1ce61f25acc86d04ed14430e7b
RIPEMD160(TenFourFoxG5-FPR28.app.zip)= 7d9c2f01a4572135b0d5057db5a98b77f577b25e
</pre>

### [TenFourFox FPR27](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes27)

<pre>
RIPEMD160(TenFourFoxDebug-FPR27.app.zip)= d4196194faf73bae8c816831016148780707b7ca
RIPEMD160(TenFourFoxG3-FPR27.app.zip)= d6640ece369b17380be91c09f9fda1aedd2ca5a8
RIPEMD160(TenFourFox7400-FPR27.app.zip)= 2103f711d095fd0ba860ab8988de7fcdf2966d26
RIPEMD160(TenFourFox7450-FPR27.app.zip)= b8efe620c1ce04902039bdf1af562a30fd39f1ea
RIPEMD160(TenFourFoxG5-FPR27.app.zip)= 14f30228d54a84ddffe63b6c2145386ef7a44be8
</pre>

## Unstable release hashes

### [TenFourFox FPR29b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes29)

<pre>
RIPEMD160(TenFourFoxDebug-FPR29b1.app.zip)= 90f5528c1ed04c7ee3334ca04555f9ee64ea766c
RIPEMD160(TenFourFoxG3-FPR29b1.app.zip)= 0b5dc0ed56268e88e75d927460a23afac5dd5ec0
RIPEMD160(TenFourFox7400-FPR29b1.app.zip)= f8ca0d9e7455a88e5f5555a042e215cc170b8f32
RIPEMD160(TenFourFox7450-FPR29b1.app.zip)= 0ea8925d2f5aa8d0228010b7bbdd91f0d65ecc13
RIPEMD160(TenFourFoxG5-FPR29b1.app.zip)= 1cf0154f931be0b76554ba0fdd25f05ca1907830
</pre>

### [TenFourFox FPR28b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes28)

<pre>
RIPEMD160(TenFourFoxDebug-FPR28b1.app.zip)= 56d75a14b8f7517057a2433c53bff2ccaef03680
RIPEMD160(TenFourFoxG3-FPR28b1.app.zip)= 25cc18926689b18c33f817fffefddf56434e315d
RIPEMD160(TenFourFox7400-FPR28b1.app.zip)= a72f0cbff77eead4b8e0861328d92ca7e0cf0370
RIPEMD160(TenFourFox7450-FPR28b1.app.zip)= 74b3d91180a7988a247ee1f8420868909c74eb40
RIPEMD160(TenFourFoxG5-FPR28b1.app.zip)= 68b75756b37f5847e48e26d612323ca0862e78cf
</pre>
