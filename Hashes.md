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

### TenFourFox FPR20

<pre>
RIPEMD160(TenFourFoxDebug-FPR20.app.zip)= 588331adde17ba87ea7d733088c61fb2e46d580c
RIPEMD160(TenFourFoxG3-FPR20.app.zip)= c23461476792862304944571d6b2666c7975077c
RIPEMD160(TenFourFox7400-FPR20.app.zip)= 3d29e811719eba8ce0f64afe3968ac7abac045a6
RIPEMD160(TenFourFox7450-FPR20.app.zip)= 490366f1080286e981b97ecfb4aad7e02a357471
RIPEMD160(TenFourFoxG5-FPR20.app.zip)= fffe7eaebeece75ab6c5342775f2a926550aa7db
</pre>

### TenFourFox FPR19

<pre>
RIPEMD160(TenFourFoxDebug-FPR19.app.zip)= c776edfde57c036aa2c3f312cb82178ad7fd533b
RIPEMD160(TenFourFoxG3-FPR19.app.zip)= daa3ebb8598c9f7edc43e812e17e384a032b2cf5
RIPEMD160(TenFourFox7400-FPR19.app.zip)= 41efa3bc188607b2c0551f4a0ac2a7331ff1f89d
RIPEMD160(TenFourFox7450-FPR19.app.zip)= 4b96b198ac147c6c6d6520f7eff32a9b8e671a8c
RIPEMD160(TenFourFoxG5-FPR19.app.zip)= ac04bffe66438cb7b44cf05f16043f7fbbccc454
</pre>

## Unstable release hashes

### TenFourFox FPR20b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR20b1.app.zip)= d4174639e418289467cc5e9fa5563d99506b6f70
RIPEMD160(TenFourFoxG3-FPR20b1.app.zip)= 1087813c60dd1dd32c885afd0f4ee799701a15d0
RIPEMD160(TenFourFox7400-FPR20b1.app.zip)= 43e6d76e687f2962d9978289eff8fdab0daea9be
RIPEMD160(TenFourFox7450-FPR20b1.app.zip)= 39e99dc3b6fc8689f1034c33e6f988e1a0f5f93d
RIPEMD160(TenFourFoxG5-FPR20b1.app.zip)= b28bae53b40eb740a8b6cb33a4fe45d4d42a5bc4
</pre>

### TenFourFox FPR19b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR19b1.app.zip)= bccd06f58f598ca44b2acb86e5d26b1135d61846
RIPEMD160(TenFourFoxG3-FPR19b1.app.zip)= f8593bd37c087d35f1cea2807e1e0b286dd7152a
RIPEMD160(TenFourFox7400-FPR19b1.app.zip)= e2faff1d0887c041f3129b99691ea219b97d4e49
RIPEMD160(TenFourFox7450-FPR19b1.app.zip)= e62cd5b362d4fe7413db4a0aa8a04612e9ac0d40
RIPEMD160(TenFourFoxG5-FPR19b1.app.zip)= 0ed89fb2a8df43dd4a81dd0e6244fc9a93b39da4
</pre>
