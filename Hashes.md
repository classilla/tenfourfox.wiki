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

### [TenFourFox FPR27](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes27)

<pre>
RIPEMD160(TenFourFoxDebug-FPR27.app.zip)= d4196194faf73bae8c816831016148780707b7ca
RIPEMD160(TenFourFoxG3-FPR27.app.zip)= d6640ece369b17380be91c09f9fda1aedd2ca5a8
RIPEMD160(TenFourFox7400-FPR27.app.zip)= 2103f711d095fd0ba860ab8988de7fcdf2966d26
RIPEMD160(TenFourFox7450-FPR27.app.zip)= b8efe620c1ce04902039bdf1af562a30fd39f1ea
RIPEMD160(TenFourFoxG5-FPR27.app.zip)= 14f30228d54a84ddffe63b6c2145386ef7a44be8
</pre>

### [TenFourFox FPR26](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes26)

<pre>
RIPEMD160(TenFourFoxDebug-FPR26.app.zip)= cf2dacf32c3afc7b96feb06c8dfdc96c4f3d5d78
RIPEMD160(TenFourFoxG3-FPR26.app.zip)= 891a3d122b5cddb21702437a8f2b0baae5b1dc7e
RIPEMD160(TenFourFox7400-FPR26.app.zip)= fb328d3ebf85fa1b0332206378cbc23bcf0c539a
RIPEMD160(TenFourFox7450-FPR26.app.zip)= 7117381fe696398315aaa7be6f1d864e69bc6d36
RIPEMD160(TenFourFoxG5-FPR26.app.zip)= de4244b7365188f2754f8960b8c12bf1728737f2
</pre>

## Unstable release hashes

### [TenFourFox FPR27b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes27)

<pre>
RIPEMD160(TenFourFoxDebug-FPR27b1.app.zip)= 046b35634db900b6c6a0cd44e65fb557953255d5
RIPEMD160(TenFourFoxG3-FPR27b1.app.zip)= 926d200c3b3ed25b4c8d7561d923b5485e73e995
RIPEMD160(TenFourFox7400-FPR27b1.app.zip)= f2ac30778ac82d9afa148e4532be88674a70c074
RIPEMD160(TenFourFox7450-FPR27b1.app.zip)= d5f5aa392cd151a1bbbf7aa0e4c1351dea7605c9
RIPEMD160(TenFourFoxG5-FPR27b1.app.zip)= 590283427466ec43016958f3fb6f10b5c093999b
</pre>

### [TenFourFox FPR26b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes26)

<pre>
RIPEMD160(TenFourFoxDebug-FPR26b1.app.zip)= 5dd32d90c64cf1d45330983c308e0c8b9e817ce9
RIPEMD160(TenFourFoxG3-FPR26b1.app.zip)= b5cb8e2f5c1a28de77e30ab702611b8ba1d99cfb
RIPEMD160(TenFourFox7400-FPR26b1.app.zip)= 024ba7699b572c8fd8e1d30a6ad414164c0ee4a0
RIPEMD160(TenFourFox7450-FPR26b1.app.zip)= c36aa2ab6276ea9d7f829f5bc5e0ba78d27e9d43
RIPEMD160(TenFourFoxG5-FPR26b1.app.zip)= c391ae4ced534b5f118659eb35a5ed76f9711ce6
</pre>

