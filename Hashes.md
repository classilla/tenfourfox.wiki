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

### TenFourFox 45.5.1

<pre>
RIPEMD160(TenFourFoxG3-45.5.1.app.zip)= 53bf0f20b79236039e66b0c6ea9af8581ab16a6f
RIPEMD160(TenFourFox7400-45.5.1.app.zip)= 0d36f23fe3afe94f619f9b0c2d51adc9fe99c860
RIPEMD160(TenFourFox7450-45.5.1.app.zip)= 553174aaea654d606d2effb4faf30625101be045
RIPEMD160(TenFourFoxG5-45.5.1.app.zip)= d8f847eeb89b8755c4d31590355c42fffbc3ee25
RIPEMD160(TenFourFox45E-changesets-20161130.zip)= 60f0569110be5551d9cb2020749a8b8bf9e7e4b2
</pre>

### TenFourFox 45.5.0

<pre>
RIPEMD160(TenFourFoxG3-45.5.0.app.zip)= 07d15479037046fb4577b657fb6cb68895d599d6
RIPEMD160(TenFourFox7400-45.5.0.app.zip)= 7d025ba3edc9e3b7b0e48eda89d383cdf33353b6
RIPEMD160(TenFourFox7450-45.5.0.app.zip)= 73d664fc29e8ba1db9410d745b81f9f02c1ceec7
RIPEMD160(TenFourFoxG5-45.5.0.app.zip)= b0101527f472de801e9498c94e67dc5fcb197eeb
RIPEMD160(TenFourFox45E-changesets-20161110.zip)= 2f9ac21fbba3f7aa5b690c8ec096ccc803a49f18
</pre>

## Unstable release hashes

### TenFourFox 45.6.0b1

<pre>
RIPEMD160(TenFourFoxG3-45.6.0b1.app.zip)= c357baa857b960c1c33afabb453c1a286301c45b
RIPEMD160(TenFourFox7400-45.6.0b1.app.zip)= e9da6bf5c083e6e6e1aa50001c4474b6d914b82b
RIPEMD160(TenFourFox7450-45.6.0b1.app.zip)= d606f5e6072fd509b0d30c0eeb954ba1dca643a3
RIPEMD160(TenFourFoxG5-45.6.0b1.app.zip)= 021bbc9f3465352911268ea6f7662a268a8ad066
RIPEMD160(TenFourFox45E-changesets-20161201.zip)= 9f3ba2a33b7800ce7b203a2d4b51fa2053b206e0
</pre>

### TenFourFox 45.5.0b2

<pre>
RIPEMD160(TenFourFoxG3-45.5.0b2.app.zip)= 5015a8aeb108c31b8a1a81d6a1ef3765f2fa0b0a
RIPEMD160(TenFourFox7400-45.5.0b2.app.zip)= 9af95cbb7ad5569ef7858251bed435827a94bba4
RIPEMD160(TenFourFox7450-45.5.0b2.app.zip)= 76f6de402496c5539f229de67fdc3f587e38e486
RIPEMD160(TenFourFoxG5-45.5.0b2.app.zip)= 6e5011cdd042ed222f37a665d8ecc239633e186a
RIPEMD160(TenFourFox45E-changesets-20161015.zip)= ea7bce12c1e98d459d901f11be1b37b9ceccd590
</pre>

