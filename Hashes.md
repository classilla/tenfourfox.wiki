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

### TenFourFox FPR8b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR8b1.app.zip)= 85a628bfe8ce62bf62f394d1b8c38a4eaa0ffb98
RIPEMD160(TenFourFoxG3-FPR8b1.app.zip)= a56910136248614ca75da8b2f7370f3b6de08d1e
RIPEMD160(TenFourFox7400-FPR8b1.app.zip)= 12e3fc59d71f0f8aae37e3c8555a75c999ac5a5f
RIPEMD160(TenFourFox7450-FPR8b1.app.zip)= bd229432868db453a9465260a1a3cf8c775fa6bd
RIPEMD160(TenFourFoxG5-FPR8b1.app.zip)= 68a69c3e5793efdf08b34fb89b808ef70494712d
</pre>

### TenFourFox FPR7b3

<pre>
RIPEMD160(TenFourFoxDebug-FPR7b3.app.zip)= 1ca00628ba211b83eb9fb94ae9b0cf25a2f27d9f
RIPEMD160(TenFourFoxG3-FPR7b3.app.zip)= ab5ffea6f7cbb80bb09d96d63070b4f3937e2abe
RIPEMD160(TenFourFox7400-FPR7b3.app.zip)= c6551a653a95c1b1530b8bb63c76a3051621061d
RIPEMD160(TenFourFox7450-FPR7b3.app.zip)= 72ddcce3573d9bb113370cd230123a438d3b794b
RIPEMD160(TenFourFoxG5-FPR7b3.app.zip)= 37eb0772500b713508ca33dbd3e7771de56cbe5b
</pre>
