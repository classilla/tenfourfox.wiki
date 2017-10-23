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

### TenFourFox FPR3

<pre>
RIPEMD160(TenFourFoxDebug-FPR3.app.zip)= c06d2f6ec7fc72e2beb2b2e608532795932d8536
RIPEMD160(TenFourFoxG3-FPR3.app.zip)= 06716741e712427f1c31a7bd4eb3cb376f0a8955
RIPEMD160(TenFourFox7400-FPR3.app.zip)= 30048e53da91138d296aac2b1818d10333c685cc
RIPEMD160(TenFourFox7450-FPR3.app.zip)= 3ec7e00f775dc5ccd148c1e189488f957cc555af
RIPEMD160(TenFourFoxG5-FPR3.app.zip)= 5a294a2cb8ce687b1150032755b4e611a992eb82
</pre>

### TenFourFox FPR2

<pre>
RIPEMD160(TenFourFoxDebug-FPR2.app.zip)= b3aa0da1f67bbf66a23e321ed63a2b9bb7b61e4c
RIPEMD160(TenFourFoxG3-FPR2.app.zip)= 6effd147ede50de9c310d39b0a4f6481073f8be7
RIPEMD160(TenFourFox7400-FPR2.app.zip)= bc4f782a195505f1eeaac16e6500bbdda7b95af3
RIPEMD160(TenFourFox7450-FPR2.app.zip)= 0c3a3d7b32ccf7bde7a07bd29b19a7f167fb4bcc
RIPEMD160(TenFourFoxG5-FPR2.app.zip)= a5faff78363a628c4570d70fd218a2f3c5b30e08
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

