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

### [TenFourFox FPR26](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes26)

<pre>
RIPEMD160(TenFourFoxDebug-FPR26.app.zip)= cf2dacf32c3afc7b96feb06c8dfdc96c4f3d5d78
RIPEMD160(TenFourFoxG3-FPR26.app.zip)= 891a3d122b5cddb21702437a8f2b0baae5b1dc7e
RIPEMD160(TenFourFox7400-FPR26.app.zip)= fb328d3ebf85fa1b0332206378cbc23bcf0c539a
RIPEMD160(TenFourFox7450-FPR26.app.zip)= 7117381fe696398315aaa7be6f1d864e69bc6d36
RIPEMD160(TenFourFoxG5-FPR26.app.zip)= de4244b7365188f2754f8960b8c12bf1728737f2
</pre>

### [TenFourFox FPR25](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes25)

<pre>
RIPEMD160(TenFourFoxDebug-FPR25.app.zip)= c0f7a8f7c9abe13fcdf6b718f6fe6a52b68923ad
RIPEMD160(TenFourFoxG3-FPR25.app.zip)= b7f7915df83240b546a606325780f951ba920a70
RIPEMD160(TenFourFox7400-FPR25.app.zip)= a9faef73f500d8aeca99ec7966f49ac79ffd6e6e
RIPEMD160(TenFourFox7450-FPR25.app.zip)= 17c3f5997ce045a577f35f307de9f9ad40a30337
RIPEMD160(TenFourFoxG5-FPR25.app.zip)= 3f4143cd6ccaaede82ae966ed2dc1590526cef48
</pre>

## Unstable release hashes

### [TenFourFox FPR26b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes26)

<pre>
RIPEMD160(TenFourFoxDebug-FPR26b1.app.zip)= 5dd32d90c64cf1d45330983c308e0c8b9e817ce9
RIPEMD160(TenFourFoxG3-FPR26b1.app.zip)= b5cb8e2f5c1a28de77e30ab702611b8ba1d99cfb
RIPEMD160(TenFourFox7400-FPR26b1.app.zip)= 024ba7699b572c8fd8e1d30a6ad414164c0ee4a0
RIPEMD160(TenFourFox7450-FPR26b1.app.zip)= c36aa2ab6276ea9d7f829f5bc5e0ba78d27e9d43
RIPEMD160(TenFourFoxG5-FPR26b1.app.zip)= c391ae4ced534b5f118659eb35a5ed76f9711ce6
</pre>

### [TenFourFox FPR25b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes25)

<pre>
RIPEMD160(TenFourFoxDebug-FPR25b1.app.zip)= f926dfeaf02ccc7223b337d46f0956a3a9a6f939
RIPEMD160(TenFourFoxG3-FPR25b1.app.zip)= 6a4cbe06672725688c6e8863be61590e7217e1cc
RIPEMD160(TenFourFox7400-FPR25b1.app.zip)= 0b523d69dfef3947df1a27431c21db519e86960e
RIPEMD160(TenFourFox7450-FPR25b1.app.zip)= 9901a4cb552493e47cd4a572e4de7dce50c03c74
RIPEMD160(TenFourFoxG5-FPR25b1.app.zip)= 8661eee8d3c60cdd39bdda89ee199baa1c8aee14
</pre>

