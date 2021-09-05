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

### [TenFourFox FPR32 (SPR4)](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32.4.app.zip)= e900431c013d5ff14dea538fe60bb733ea9a6d53
RIPEMD160(TenFourFoxG3-FPR32.4.app.zip)= 67b4b24edb2bb501101860eb332fc88f00ea69bf
RIPEMD160(TenFourFox7400-FPR32.4.app.zip)= 357f595ab7e3b80f297067a7eb93bba9a9a953e4
RIPEMD160(TenFourFox7450-FPR32.4.app.zip)= 6ec735328426e9427a497aa6819afd8112f523c9
RIPEMD160(TenFourFoxG5-FPR32.4.app.zip)= 4413c344af6bf69fe86ff785f697abb2746ecb57
</pre>

### [TenFourFox FPR32 (SPR3)](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32.3.app.zip)= 10c8419387dd6fcd67cbe1d9cb0a01dc22a3b1cf
RIPEMD160(TenFourFoxG3-FPR32.3.app.zip)= db6f9cb28bda7dd6d052d8ee542d19c02a667b0a
RIPEMD160(TenFourFox7400-FPR32.3.app.zip)= cde147b1db9e1722ecba98c492694109483d9b84
RIPEMD160(TenFourFox7450-FPR32.3.app.zip)= 0ff6aec55087a4a8beea05df0f609e7459101efe
RIPEMD160(TenFourFoxG5-FPR32.3.app.zip)= 4fc4157db8d1328acc4daf35afc1e21f63a08119
</pre>
