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

### TenFourFox FPR14 SPR1

<pre>
RIPEMD160(TenFourFoxG3-FPR14.1.app.zip)= 8e2a0a08376eee24447cd59e160cbd6553806bd5
RIPEMD160(TenFourFox7400-FPR14.1.app.zip)= 2a5d88add8f14e2e3c88ef7d2aeb8b3018838760
RIPEMD160(TenFourFox7450-FPR14.1.app.zip)= e21616ea678fe5bff6435bcec82b6d9dd9fee06b
RIPEMD160(TenFourFoxG5-FPR14.1.app.zip)= ce48c49d7d84df02864a27e3ca58c2cb0ec3078f
</pre>
### TenFourFox FPR14

<pre>
RIPEMD160(TenFourFoxDebug-FPR14.app.zip)= 88354c4e931e09eb1888e3d8b5314a23e600ddb9
RIPEMD160(TenFourFoxG3-FPR14.app.zip)= d11f6a532d2ce3a5ade6a5afb92e1f92fd839ef3
RIPEMD160(TenFourFox7400-FPR14.app.zip)= 98253d78721a31054cb8f7e6a889ae2c43851ffa
RIPEMD160(TenFourFox7450-FPR14.app.zip)= c80fae867daf4b994c6a345ef8d5c7fccf2cef16
RIPEMD160(TenFourFoxG5-FPR14.app.zip)= e6b80299792724f1f1151ccd532e56bd897c6e01
</pre>

### TenFourFox FPR13 SPR1

<pre>
RIPEMD160(TenFourFoxG3-FPR13.1.app.zip)= f85e902747d3ceccbbea6fe9800abbf12c476dc5
RIPEMD160(TenFourFox7400-FPR13.1.app.zip)= ee4bb0eb3b55e51f0ef66b27d043eabb0a63cc00
RIPEMD160(TenFourFox7450-FPR13.1.app.zip)= 25db6c9d71c814fe9404b3f954d9c925a3f833c4
RIPEMD160(TenFourFoxG5-FPR13.1.app.zip)= 92c28aee58a0a1f70455daae1aabef0dbae5629f
</pre>

## Unstable release hashes

### TenFourFox FPR14b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR14b1.app.zip)= b6fc1263899bba72d35fceff07f4d1a35d7d1192
RIPEMD160(TenFourFoxG3-FPR14b1.app.zip)= 23d992f61eab6636820a04ad3bc258b6a08035a7
RIPEMD160(TenFourFox7400-FPR14b1.app.zip)= 7089f0a53a3095a2aa821c1a6d443fc5292e3529
RIPEMD160(TenFourFox7450-FPR14b1.app.zip)= c245b89c1cda78f51fda8cf939865a0fdde5ca72
RIPEMD160(TenFourFoxG5-FPR14b1.app.zip)= 79da0faf555dac51d92d4b3ae9beaa6bdb9a958e
</pre>

### TenFourFox FPR13b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR13b1.app.zip)= b2152cd581c55ed4b81ccb1460edd4cc186169b5
RIPEMD160(TenFourFoxG3-FPR13b1.app.zip)= 59f0a1dd9ca1af930062d97342917f4346d1df0d
RIPEMD160(TenFourFox7400-FPR13b1.app.zip)= 4d48dd52c92ec29d06ecbcd6f76112022b71f7d0
RIPEMD160(TenFourFox7450-FPR13b1.app.zip)= 51276c82bfb7ea6e896a3e65a184bb8fc327d45f
RIPEMD160(TenFourFoxG5-FPR13b1.app.zip)= 15ce3e9863087b4be434be544e0cfcc0b18b3b2d
</pre>
