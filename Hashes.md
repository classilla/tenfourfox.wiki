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

### TenFourFox FPR10

<pre>
RIPEMD160(TenFourFoxDebug-FPR10.app.zip)= 5454302c99ea975f4767febb0c8c8e8159a422ef
RIPEMD160(TenFourFoxG3-FPR10.app.zip)= 44803cf037f2f159753fb8e3004823b7088cf2b1
RIPEMD160(TenFourFox7400-FPR10.app.zip)= f9817af63b279213dc113f67f5fc480915998e4e
RIPEMD160(TenFourFox7450-FPR10.app.zip)= 1e1998bd2aacd27737289d1d02d1ab71737043c6
RIPEMD160(TenFourFoxG5-FPR10.app.zip)= 1cee8e2c71bc4019bd43432ca8033e23c32809ec
</pre>

### TenFourFox FPR9

<pre>
RIPEMD160(TenFourFoxG3-FPR9.app.zip)= ac8fe844885dca9ea9f5d2ef923d83193b9065e3
RIPEMD160(TenFourFox7400-FPR9.app.zip)= efb77dd88f3b56838d406e277d9cd73e4b8d4dff
RIPEMD160(TenFourFox7450-FPR9.app.zip)= 6c6f9c9815718e74146418adeae4fd8ef51c3a50
RIPEMD160(TenFourFoxG5-FPR9.app.zip)= 5d2fb8d1080641228ba7c6b2247039fd338a7706
</pre>

## Unstable release hashes

### TenFourFox FPR10b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR10b1.app.zip)= 0e6495aed6c77d6d07fa001c283145d8f21420c5
RIPEMD160(TenFourFoxG3-FPR10b1.app.zip)= 2211a29eaf71b5e5d5a5e74b6ad6f19b8a230cbc
RIPEMD160(TenFourFox7400-FPR10b1.app.zip)= 1be3c1560c54d7462cdd1e6827b4dd454bea7dd9
RIPEMD160(TenFourFox7450-FPR10b1.app.zip)= 11b82ab46ac701ba9de619fa4bfcb071633d1fd5
RIPEMD160(TenFourFoxG5-FPR10b1.app.zip)= 613d4f11abfa4f622a2d364c32388e82cd08b079
</pre>

### TenFourFox FPR9b3

<pre>
RIPEMD160(TenFourFoxDebug-FPR9b3.app.zip)= 537822660eb281dc024096a92be1855421802816
RIPEMD160(TenFourFoxG3-FPR9b3.app.zip)= cdd840f1e6022dbfbef321d975e22079f6c48c8b
RIPEMD160(TenFourFox7400-FPR9b3.app.zip)= 2ef5fa13a47c2f8cfb334ac59b93191921b4840b
RIPEMD160(TenFourFox7450-FPR9b3.app.zip)= a5e3f3a2ce988d1f33d84266dc02c39e55cbd3d0
RIPEMD160(TenFourFoxG5-FPR9b3.app.zip)= 408a83ade3dacf3be2b7fec1a0f669c66492d96b
</pre>