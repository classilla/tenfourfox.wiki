**If there is not a padlock icon in the address bar or the address is not `https://github.com`, then this document could have been tampered with in-transit. Please verify that your browser securely accessed this document before using the hashes below.**

## How to verify a TenFourFox package

If you are downloading TenFourFox on a hostile or insecure network where data could be tampered with, or just want to make sure it downloaded correctly before filing a trouble ticket, you can certify your download with the hashes below.

To check the hash for your file, download it from SourceForge, but do not decompress it. Start `Terminal.app` (located in the `Utilities` folder within the `/Applications` folder). At the prompt, type (but do not press RETURN yet):

    openssl dgst -ripemd160 

_Type a single space after the text above._ Then, drag the `.zip` file you downloaded into the Terminal window. Its path will be added to the command. Now press RETURN in the Terminal window. You should see a result like this:

    RIPEMD160(TenFourFox7450-31.2.0.app.zip)= e6637dff473f68d2b4a4b6b920c70183d8658dea

Verify it in the table below (make sure you are looking at the right version and filename). If this matches, you can be very confident that your browser was downloaded correctly and was not tampered with during transit. You can continue with decompressing and installing it at this point.

Only the last two versions are displayed. You should always use the most current version if you are in a security-sensitive situation.

## Stable release hashes

### TenFourFox 38.7.0

<pre>
RIPEMD160(TenFourFoxG3-38.7.0.app.zip)= 664f4934e4d06b1cf291f0de1d0d14757d26c33b
RIPEMD160(TenFourFox7400-38.7.0.app.zip)= d10aea8b913e7cafe9cbd58eab8dd000f221cc32
RIPEMD160(TenFourFox7450-38.7.0.app.zip)= 6b4a22453c5c9c0bd339a874009840b97f462343
RIPEMD160(TenFourFoxG5-38.7.0.app.zip)= 1116564d5a09c3ddd74d6b5fb9fab5d42b8a27ee
RIPEMD160(TenFourFox38E-changesets-20160302.zip)= bcdfb1cd6428662f52fef2b2286bc22ad4ee8639
</pre>

### TenFourFox 38.6.1

<pre>
RIPEMD160(TenFourFoxG3-38.6.1.app.zip)= fff48f49fd4f2bc755069eb4cf449fe9d16c104a
RIPEMD160(TenFourFox7400-38.6.1.app.zip)= 89f8eb1b925e4b4ef00d5010b22320f6e8a83a54
RIPEMD160(TenFourFox7450-38.6.1.app.zip)= 9118c6c3d54ddc35d9f09c06216720abeb0eb781
RIPEMD160(TenFourFoxG5-38.6.1.app.zip)= 5175551f20e835c61319162392c0f2676a266aa3
RIPEMD160(TenFourFox38E-changesets-20160213.zip)= bcdfb1cd6428662f52fef2b2286bc22ad4ee8639
</pre>

## Unstable release hashes

There are no current unstable releases as of this writing.