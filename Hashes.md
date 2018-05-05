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

### TenFourFox FPR7

<pre>
RIPEMD160(TenFourFoxG3-FPR7.app.zip)= 3811dd0cde27383c7e65dfd67926f024ecd023df
RIPEMD160(TenFourFox7400-FPR7.app.zip)= 6b8e326f8ead90463ed2e8895575b232abf1ad26
RIPEMD160(TenFourFox7450-FPR7.app.zip)= cc8b577c75ca07f3f87b9490c2da4bcf4ba1bbad
RIPEMD160(TenFourFoxG5-FPR7.app.zip)= 32be44ca37e5969502f14f1f119a93a399fe930b
</pre>

### TenFourFox FPR6 SPR1

<pre>
RIPEMD160(TenFourFoxG3-FPR6.1.app.zip)= 75a1a78604ffc436af8ce8d0f17cbea1244003cd
RIPEMD160(TenFourFox7400-FPR6.1.app.zip)= b47434296ff6c1942ab7b0f7fad0b5db6eb2a916
RIPEMD160(TenFourFox7450-FPR6.1.app.zip)= a4fa44ab4d7457113135f0bbf65187e3eb7caded
RIPEMD160(TenFourFoxG5-FPR6.1.app.zip)= c9e14310d0487f5d341dcc1532f727ddb499cd54
</pre>

## Unstable release hashes

### TenFourFox FPR7b3

<pre>
RIPEMD160(TenFourFoxDebug-FPR7b3.app.zip)= 1ca00628ba211b83eb9fb94ae9b0cf25a2f27d9f
RIPEMD160(TenFourFoxG3-FPR7b3.app.zip)= ab5ffea6f7cbb80bb09d96d63070b4f3937e2abe
RIPEMD160(TenFourFox7400-FPR7b3.app.zip)= c6551a653a95c1b1530b8bb63c76a3051621061d
RIPEMD160(TenFourFox7450-FPR7b3.app.zip)= 72ddcce3573d9bb113370cd230123a438d3b794b
RIPEMD160(TenFourFoxG5-FPR7b3.app.zip)= 37eb0772500b713508ca33dbd3e7771de56cbe5b
</pre>

### TenFourFox FPR7b2

<pre>
RIPEMD160(TenFourFoxDebug-FPR7b2.app.zip)= 2582a2968494b0cf1e185d4787f7b7da0a20f91f
RIPEMD160(TenFourFoxG3-FPR7b2.app.zip)= 1c542aa91540119bc8ca864c74dbd836b8b99dcf
RIPEMD160(TenFourFox7400-FPR7b2.app.zip)= fbaa61dcd0b74508ba0dfd81e37b3eb8bf3a4911
RIPEMD160(TenFourFox7450-FPR7b2.app.zip)= 428f0c8c9c0f8269b8ab984cfcad7c364253f05f
RIPEMD160(TenFourFoxG5-FPR7b2.app.zip)= 48c64891cef630034f852876fde1c9da28fdd56d
</pre>

### TenFourFox FPR7b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR7b1.app.zip)= 6211be60b670aea24ec8789257f3eeb91a24e8dc
RIPEMD160(TenFourFoxG3-FPR7b1.app.zip)= f003e7b688748a81d253e5531c65f3490d0fe844
RIPEMD160(TenFourFox7400-FPR7b1.app.zip)= 6ab03169af8bcadfeeb10dbd54d7fa54b786cfeb
RIPEMD160(TenFourFox7450-FPR7b1.app.zip)= 3c9e420e0735df8188b987a1a0c19bce88a6ad06
RIPEMD160(TenFourFoxG5-FPR7b1.app.zip)= 18b70d824aa9f16138c687a122eff67a8529db9b
</pre>

### TenFourFox FPR6b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR6b1.app.zip)= 93d6de5273bd0672e5f51c589420bc57efda5c45
RIPEMD160(TenFourFoxG3-FPR6b1.app.zip)= b640006883f7788e537e2574a05cd7b8e9b7ca3f
RIPEMD160(TenFourFox7400-FPR6b1.app.zip)= cbb86c595354154372b63c92b496cd760c839229
RIPEMD160(TenFourFox7450-FPR6b1.app.zip)= b82664ceeabb5f2f8bf4d6609afea2d6d1a3bdd3
RIPEMD160(TenFourFoxG5-FPR6b1.app.zip)= 3dc95b224a7dd7eea754d2024ef216bf2441913b
</pre>
