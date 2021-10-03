**No further official builds are planned. The hashes below will not be further updated.**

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

### [TenFourFox FPR32 (SPR5)](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32.5.app.zip)= 62f6021dc9ea10a73ef9c199f562732abe978a22
RIPEMD160(TenFourFoxG3-FPR32.5.app.zip)= 7f3cbb70ec0734c27d9a4b3f5b553080299c7644
RIPEMD160(TenFourFox7400-FPR32.5.app.zip)= 4bb8b36bdbcb3d839a433353d9ce7a9e5c8a72a1
RIPEMD160(TenFourFox7450-FPR32.5.app.zip)= aa2896c441a2750dab8e5f07d80a1c3b6f293a0d
RIPEMD160(TenFourFoxG5-FPR32.5.app.zip)= d4b1cc4c6872c993d9907745ae342697529ce937
</pre>

### [TenFourFox FPR32 (SPR4)](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32.4.app.zip)= e900431c013d5ff14dea538fe60bb733ea9a6d53
RIPEMD160(TenFourFoxG3-FPR32.4.app.zip)= 67b4b24edb2bb501101860eb332fc88f00ea69bf
RIPEMD160(TenFourFox7400-FPR32.4.app.zip)= 357f595ab7e3b80f297067a7eb93bba9a9a953e4
RIPEMD160(TenFourFox7450-FPR32.4.app.zip)= 6ec735328426e9427a497aa6819afd8112f523c9
RIPEMD160(TenFourFoxG5-FPR32.4.app.zip)= 4413c344af6bf69fe86ff785f697abb2746ecb57
</pre>
