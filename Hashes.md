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

### [TenFourFox FPR25](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes25)

<pre>
RIPEMD160(TenFourFoxDebug-FPR25.app.zip)= c0f7a8f7c9abe13fcdf6b718f6fe6a52b68923ad
RIPEMD160(TenFourFoxG3-FPR25.app.zip)= b7f7915df83240b546a606325780f951ba920a70
RIPEMD160(TenFourFox7400-FPR25.app.zip)= a9faef73f500d8aeca99ec7966f49ac79ffd6e6e
RIPEMD160(TenFourFox7450-FPR25.app.zip)= 17c3f5997ce045a577f35f307de9f9ad40a30337
RIPEMD160(TenFourFoxG5-FPR25.app.zip)= 3f4143cd6ccaaede82ae966ed2dc1590526cef48
</pre>

### [TenFourFox FPR24](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes24)

<pre>
RIPEMD160(TenFourFoxDebug-FPR24.app.zip)= ef321e7e4e1995ed74bb3a4a99ad8d0d8d1a5b13
RIPEMD160(TenFourFoxG3-FPR24.app.zip)= 5a8883b69472a7656e6ddc6ad508f869ebf63e89
RIPEMD160(TenFourFox7400-FPR24.app.zip)= 4f9b274d1935fcea1411de527b21263c83814160
RIPEMD160(TenFourFox7450-FPR24.app.zip)= ddc49e57cfa2d5fe5dda1e6779961f869423492a
RIPEMD160(TenFourFoxG5-FPR24.app.zip)= 073a0476ebdb69ca02353336647c1b4dc588c596
</pre>

## Unstable release hashes

### [TenFourFox FPR25b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes25)

<pre>
RIPEMD160(TenFourFoxDebug-FPR25b1.app.zip)= f926dfeaf02ccc7223b337d46f0956a3a9a6f939
RIPEMD160(TenFourFoxG3-FPR25b1.app.zip)= 6a4cbe06672725688c6e8863be61590e7217e1cc
RIPEMD160(TenFourFox7400-FPR25b1.app.zip)= 0b523d69dfef3947df1a27431c21db519e86960e
RIPEMD160(TenFourFox7450-FPR25b1.app.zip)= 9901a4cb552493e47cd4a572e4de7dce50c03c74
RIPEMD160(TenFourFoxG5-FPR25b1.app.zip)= 8661eee8d3c60cdd39bdda89ee199baa1c8aee14
</pre>

### [TenFourFox FPR24b1](https://github.com/classilla/tenfourfox/wiki/ZZFPRReleaseNotes24)

<pre>
RIPEMD160(TenFourFoxDebug-FPR24b1.app.zip)= 34252da66f8cc10b9c0c296559389929b1a8c588
RIPEMD160(TenFourFoxG3-FPR24b1.app.zip)= 3186a8d53dc6fc42009623c237f564ad93a9e4d2
RIPEMD160(TenFourFox7400-FPR24b1.app.zip)= 55532b3dd66341a1110646d7c2a7e62148cb6657
RIPEMD160(TenFourFox7450-FPR24b1.app.zip)= 20bad48210cee3d66771bbee8cac4639424e2a93
RIPEMD160(TenFourFoxG5-FPR24b1.app.zip)= a82702eb4e916be2227b938af9b56c848848e69a
</pre>

