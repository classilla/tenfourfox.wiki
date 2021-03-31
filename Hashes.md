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

### [TenFourFox FPR31](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes31)

<pre>
RIPEMD160(TenFourFoxDebug-FPR31.app.zip)= fcfcb0e8ba75df68157cee41660c8fe3d1c51b96
RIPEMD160(TenFourFoxG3-FPR31.app.zip)= 612a30702d21760c0b5de3a2d7f47578d26e305d
RIPEMD160(TenFourFox7400-FPR31.app.zip)= dd83a6ebf3dc3e8f5a6e186ae77ef130e6b16e90
RIPEMD160(TenFourFox7450-FPR31.app.zip)= 108614b0ca3afbe4263f2600fdf00f041faeac07
RIPEMD160(TenFourFoxG5-FPR31.app.zip)= 7c198d4330fa0ba4aa4cefbbb483e5dd5bfe133f
</pre>

### [TenFourFox FPR30 SPR2](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes30SPR2)

<pre>
RIPEMD160(TenFourFoxDebug-FPR30.2.app.zip)= 244e0802bd9a7fcf8ce9b6d25d01c817fad39622
RIPEMD160(TenFourFoxG3-FPR30.2.app.zip)= d117d9e4e1069d5d81e6b4cdd143564518c26114
RIPEMD160(TenFourFox7400-FPR30.2.app.zip)= f7f484ddd69db51af615f34c42011727e16a1b3f
RIPEMD160(TenFourFox7450-FPR30.2.app.zip)= 770b1e4d3cca5a9fdbbd1adaab998d468a05343b
RIPEMD160(TenFourFoxG5-FPR30.2.app.zip)= e00dfadbbd91b94a61a5095962b7c571e4e53dd6
</pre>

## Unstable release hashes

### [TenFourFox FPR32b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes32)

<pre>
RIPEMD160(TenFourFoxDebug-FPR32b1.app.zip)= 896ec22f40de69626a397590bc56015f934f4de6
RIPEMD160(TenFourFoxG3-FPR32b1.app.zip)= 23a915dd755e1aab50a6d01be86275b03bf9bfa1
RIPEMD160(TenFourFox7400-FPR32b1.app.zip)= 173c8dff4609e5936b1130ec6d799ff429b25d2d
RIPEMD160(TenFourFox7450-FPR32b1.app.zip)= 2c3d53b31f8d068ec58615e0159d3df466eb1b66
RIPEMD160(TenFourFoxG5-FPR32b1.app.zip)= bb19397804c3e56791ee1bb163826a632194c42c
</pre>

### [TenFourFox FPR31b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes31)

<pre>
RIPEMD160(TenFourFoxDebug-FPR31b1.app.zip)= 4a0410870333f9d361c2289df88f8a1b2f07c2e1
RIPEMD160(TenFourFoxG3-FPR31b1.app.zip)= 33677692d80eb059fe5df0a58078fcfcccd13fde
RIPEMD160(TenFourFox7400-FPR31b1.app.zip)= 4e0e3181e8efac17dcc03cd08f997c40c22910b3
RIPEMD160(TenFourFox7450-FPR31b1.app.zip)= c5e2ee9fc0cbea871d1b8bb3f2fdae6c942158fd
RIPEMD160(TenFourFoxG5-FPR31b1.app.zip)= 12345de86ba62e9b0a2c7bd039a43b3cc9ca2ce1
</pre>
