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

### TenFourFox FPR16 SPR1

<pre>
RIPEMD160(TenFourFoxDebug-FPR16.1.app.zip)= a96120bca341552029239e4382022e5d02091ea1
RIPEMD160(TenFourFoxG3-FPR16.1.app.zip)= 3285b51d0d71fc7ee137fb71246dfb177062283c
RIPEMD160(TenFourFox7400-FPR16.1.app.zip)= 3dd2ddfdabdbc12dd1820a2500f5d508f6c3124a
RIPEMD160(TenFourFox7450-FPR16.1,app.zip)= e4e10518ddf5632aa33f8a9f7c50884ca246b755
RIPEMD160(TenFourFoxG5-FPR16.1.app.zip)= 2a1065c7bc14c447762d046a5f3c52095bba3620
</pre>

### TenFourFox FPR16

<pre>
RIPEMD160(TenFourFoxDebug-FPR16.app.zip)= 68f03f4b533d5a10aa9326251409652d4558ab83
RIPEMD160(TenFourFoxG3-FPR16.app.zip)= bc3d3af0ff8f174cdfe5ba56b398987a21287caa
RIPEMD160(TenFourFox7400-FPR16.app.zip)= 149514d6d1ca5ea18685351b9782f9a0fad9ce25
RIPEMD160(TenFourFox7450-FPR16.app.zip)= 5d95ea2fd00150ac9683a7da1a46b6d8dd73084f
RIPEMD160(TenFourFoxG5-FPR16.app.zip)= 9659bc4d33a54ea9f5d625e8d3cdb13becd757e7
</pre>

### TenFourFox FPR15

<pre>
RIPEMD160(TenFourFoxDebug-FPR15.app.zip)= f13e64a7bb03bc930c9277491d37a71173659836
RIPEMD160(TenFourFoxG3-FPR15.app.zip)= b2d1e8f71e0fc99abfd7a09d5c5b57b104e7c8aa
RIPEMD160(TenFourFox7400-FPR15.app.zip)= 389723592dea1b67906ab50cbbc60b369a532d32
RIPEMD160(TenFourFox7450-FPR15.app.zip)= 9d262d509a078b100e4f8bc734dd8fd1d23b6e6c
RIPEMD160(TenFourFoxG5-FPR15.app.zip)= 560aaf5e32e84030bf36778f8702ec1215920c93
</pre>

## Unstable release hashes

### TenFourFox FPR16b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR16b1.app.zip)= ffcf674f58c9611f3b2b85dc9d7d46261d313933
RIPEMD160(TenFourFoxG3-FPR16b1.app.zip)= 5f765d059da57c19d81ebbb42d0fcd9344c36f6d
RIPEMD160(TenFourFox7400-FPR16b1.app.zip)= e4062b4bd3367bcc53c8d60b8b88ef3d560eb61f
RIPEMD160(TenFourFox7450-FPR16b1.app.zip)= 74cc8e116f5f901d9fb7623e1a8c1e151c415f32
RIPEMD160(TenFourFoxG5-FPR16b1.app.zip)= 092be937f72a4f9a30b0115b7442f6971cb90ffe
</pre>

### TenFourFox FPR15b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR15b1.app.zip)= 471ebe53ad49022865aac4bb3d0edc18566658ea
RIPEMD160(TenFourFoxG3-FPR15b1.app.zip)= a8c0cf4d9260b231fb78e9171bca7e353aa76331
RIPEMD160(TenFourFox7400-FPR15b1.app.zip)= 01d4b7ec593998b1f67036bc80469da7d34e01f1
RIPEMD160(TenFourFox7450-FPR15b1.app.zip)= 9a33b8da506386b38ce63f784076f34768c4ca80
RIPEMD160(TenFourFoxG5-FPR15b1.app.zip)= 337215c8f21fdad42838b1c117d13b0752eab492
</pre>
