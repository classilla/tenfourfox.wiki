**If there is not a padlock icon in the address bar or the address is not `https://github.com`, then this document could have been tampered with in-transit. Please verify that your browser securely accessed this document before using the hashes below.**

## How to verify a TenFourFox package

If you are downloading TenFourFox on a hostile or insecure network where data could be tampered with, or just want to make sure it downloaded correctly before filing a trouble ticket, you can certify your download with the hashes below.

To check the hash for your file, download it from SourceForge, but do not decompress it. Start `Terminal.app` (located in the `Utilities` folder within the `/Applications` folder). At the prompt, type (but do not press RETURN yet):

    openssl dgst -ripemd160 

_Type a single space after the text above._ Then, drag the `.zip` file you downloaded into the Terminal window. Its path will be added to the command. Press RETURN in the Terminal window. You should see a result like this:

    RIPEMD160(TenFourFox7450-31.2.0.app.zip)= e6637dff473f68d2b4a4b6b920c70183d8658dea

Verify it in the table below (make sure you are looking at the right version and filename). If this matches, you can be very confident that your browser was downloaded correctly and was not tampered with during transit. You can continue with decompressing and installing it at this point.

Only the last two versions are displayed. You should always use the most current version if you are in a security-sensitive situation.

## Stable release hashes

### TenFourFox FPR4 SPR1

<pre>
RIPEMD160(TenFourFoxG3-FPR4.1.app.zip)= 5865ec62340ef7359aa2cb7f6020ae0b80f0eb6b
RIPEMD160(TenFourFox7400-FPR4.1.app.zip)= 2750d757fa1728aa41ab04b86a754452135a1f36
RIPEMD160(TenFourFox7450-FPR4.1.app.zip)= 1a673f67b4c672a08a9d04eef507fa78a1450557
RIPEMD160(TenFourFoxG5-FPR4.1.app.zip)= 56db3571da711717a17aa829b3c172a8bbb2a288
</pre>

### TenFourFox FPR4

<pre>
RIPEMD160(TenFourFoxG3-FPR4.app.zip)= 47ecd5d0c46c77c77516cc9c0ed0434d461903d6
RIPEMD160(TenFourFox7400-FPR4.app.zip)= 042eb6a290948862f812f9e50e189f66250eeade
RIPEMD160(TenFourFox7450-FPR4.app.zip)= 23a35878395b6aebe2ef1af22ecd770513fb6832
RIPEMD160(TenFourFoxG5-FPR4.app.zip)= 3e26d54a2d2233e6545ac6b2aa45c554c177e968
</pre>

## Unstable release hashes

### TenFourFox FPR4b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR4b1.app.zip)= 4efd60457d6a2cb2a83ab82e9b96841212f5fede
RIPEMD160(TenFourFoxG3-FPR4b1.app.zip)= bf49c80635103095213d1c3c8ef010feb912723b
RIPEMD160(TenFourFox7400-FPR4b1.app.zip)= a44e16ec2773008c706c165324dfa7301b50cbb9
RIPEMD160(TenFourFox7450-FPR4b1.app.zip)= 8eed0b6e4b2b7f0de7b770d1f48b699051dd8ce9
RIPEMD160(TenFourFoxG5-FPR4b1.app.zip)= a3a742ef820c94a14cb210456426a4d20e725477
</pre>

### TenFourFox FPR3b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR3b1.app.zip)= a67ff19a00370b9c5846fb21f94c8a3a4a013e54
RIPEMD160(TenFourFoxG3-FPR3b1.app.zip)= e464068911ab8f4dc2a36b4c0bde2f7101a6e1c2
RIPEMD160(TenFourFox7400-FPR3b1.app.zip)= 92b69921c703245ba82a67c5998ce96a0bc4be61
RIPEMD160(TenFourFox7450-FPR3b1.app.zip)= f2e928c2e212d60ea7d13eeca2dcbe0db9325c89
RIPEMD160(TenFourFoxG5-FPR3b1.app.zip)= c16b1f5ce7d650606473a54149ceb1a817dfe504
</pre>

