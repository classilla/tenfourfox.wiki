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

### TenFourFox FPR6 SPR1

<pre>
RIPEMD160(TenFourFoxG3-FPR6.1.app.zip)= 75a1a78604ffc436af8ce8d0f17cbea1244003cd
RIPEMD160(TenFourFox7400-FPR6.1.app.zip)= b47434296ff6c1942ab7b0f7fad0b5db6eb2a916
RIPEMD160(TenFourFox7450-FPR6.1.app.zip)= a4fa44ab4d7457113135f0bbf65187e3eb7caded
RIPEMD160(TenFourFoxG5-FPR6.1.app.zip)= c9e14310d0487f5d341dcc1532f727ddb499cd54
</pre>

### TenFourFox FPR6

<pre>
RIPEMD160(TenFourFoxDebug-FPR6.app.zip)= 962ba68acf5609e43ecaf5734ef027496fc41dc1
RIPEMD160(TenFourFoxG3-FPR6.app.zip)= 51a068922454a59a85e9fe696642adbc717fc961
RIPEMD160(TenFourFox7400-FPR6.app.zip)= 2cda10d7d0482ce83e277d803d625ab62355ebfe
RIPEMD160(TenFourFox7450-FPR6.app.zip)= 922ccd1363fcbb4ce952454fc2e3cf3ae56ee97b
RIPEMD160(TenFourFoxG5-FPR6.app.zip)= ed7f8c976c57a46357fb2819450c8c3eaef1907e
</pre>

### TenFourFox FPR5

<pre>
RIPEMD160(TenFourFoxDebug-FPR5.app.zip)= 56d0f8cd9336e4fd668b817acd54910299e2f59b
RIPEMD160(TenFourFoxG3-FPR5.app.zip)= d350b76cabd0521d9f94efbbb2db45bcd69f3b49
RIPEMD160(TenFourFox7400-FPR5.app.zip)= eda62edac6847e6b9cd0422c06f06be9a132adb1
RIPEMD160(TenFourFox7450-FPR5.app.zip)= ed19ca70e8e776aaf180290d4a6395a138317b5f
RIPEMD160(TenFourFoxG5-FPR5.app.zip)= dc4f686506ab6dbf6d88dd8eb1b45a92d5fa2def
</pre>
## Unstable release hashes

### TenFourFox FPR6b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR6b1.app.zip)= 93d6de5273bd0672e5f51c589420bc57efda5c45
RIPEMD160(TenFourFoxG3-FPR6b1.app.zip)= b640006883f7788e537e2574a05cd7b8e9b7ca3f
RIPEMD160(TenFourFox7400-FPR6b1.app.zip)= cbb86c595354154372b63c92b496cd760c839229
RIPEMD160(TenFourFox7450-FPR6b1.app.zip)= b82664ceeabb5f2f8bf4d6609afea2d6d1a3bdd3
RIPEMD160(TenFourFoxG5-FPR6b1.app.zip)= 3dc95b224a7dd7eea754d2024ef216bf2441913b
</pre>

### TenFourFox FPR5b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR5b1.app.zip)= 93ee676c1b490416b76c54a34db23fd1f3513141
RIPEMD160(TenFourFoxG3-FPR5b1.app.zip)= 9201b58056a1aca0bf424691ef2769820597088a
RIPEMD160(TenFourFox7400-FPR5b1.app.zip)= 2361a78cf2bbb0afbff93298bdd44886d5685eb0
RIPEMD160(TenFourFox7450-FPR5b1.app.zip)= 94b84fcd4af6ff277cf352f0dbc86173ac9c313a
RIPEMD160(TenFourFoxG5-FPR5b1.app.zip)= a270050746452edd4ee65047332937efadf80a03
</pre>
