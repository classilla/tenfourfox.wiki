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

### [TenFourFox FPR32 (SPR1)](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32.1.app.zip)= 657614086bf3b514a08a87f57e400c939c88608f
RIPEMD160(TenFourFoxG3-FPR32.1.app.zip)= 141355772588e9b01ec0c620efadda2b14319d80
RIPEMD160(TenFourFox7400-FPR32.1.app.zip)= 7db8247cb48d4bf07f643f38bfa4eae02a24865c
RIPEMD160(TenFourFox7450-FPR32.1.app.zip)= 0d917b6e0854a2782b9ffac785fed0428522b490
RIPEMD160(TenFourFoxG5-FPR32.1.app.zip)= 2e1340dfefe6e42b6f492ed0e86692ad0780457d
</pre>

### [TenFourFox FPR32](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32.app.zip)= 57b14238bc2519f820cb3400db37ced933ad62d6
RIPEMD160(TenFourFoxG3-FPR32.app.zip)= f15f053ed04356844a899994c1ee578c8cc201eb
RIPEMD160(TenFourFox7400-FPR32.app.zip)= 5984fab2ebb217095da1834943754f015934bfc5
RIPEMD160(TenFourFox7450-FPR32.app.zip)= 5d201949dc0a1ac4959b7d2ac7ad4cdffc964878
RIPEMD160(TenFourFoxG5-FPR32.app.zip)= e616add48b8895c3bd51276046bb5dd1f22c949d
</pre>

