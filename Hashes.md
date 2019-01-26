**If there is not a padlock icon in the address bar or the address does not start with `https://github.com/`, then this document could have been tampered with in-transit. Please verify that your browser securely accessed this document before using the hashes below.**

## How to verify a TenFourFox package

If you are downloading TenFourFox on a hostile or insecure network where data could be tampered with, or just want to make sure it downloaded correctly before filing a trouble ticket, you can certify your download with the hashes below.

To check the hash for your file, download it from SourceForge, but do not decompress it. Start `Terminal.app` (located in the `Utilities` folder within the `/Applications` folder). At the prompt, type (but do not press RETURN yet):

    openssl dgst -ripemd160 

_Type a single space after the text above._ Then, drag the `.zip` file you downloaded into the Terminal window. Its path will be added to the command. Press RETURN in the Terminal window. You should see a result like this:

    RIPEMD160(TenFourFox7450-31.2.0.app.zip)= e6637dff473f68d2b4a4b6b920c70183d8658dea

Verify it in the table below (make sure you are looking at the right version and filename). If this matches, you can be very confident that your browser was downloaded correctly and was not tampered with during transit. You can continue with decompressing and installing it at this point.

Only the last two versions are displayed. You should always use the most current version if you are in a security-sensitive situation.

## Stable release hashes

### TenFourFox FPR12

<pre>
RIPEMD160(TenFourFoxDebug-FPR12.app.zip)= 5bad488ad23c05d18fe5d317398051d009f74e72
RIPEMD160(TenFourFoxG3-FPR12.app.zip)= 7f7fab0248c1dcf34fa0bfc93a572d19edb2da9b
RIPEMD160(TenFourFox7400-FPR12.app.zip)= 45fec04921f99fbe9fbde234b85abb8c9580c6ea
RIPEMD160(TenFourFox7450-FPR12.app.zip)= b1d92f5402eca40f52c2598ac799c48eeddc847f
RIPEMD160(TenFourFoxG5-FPR12.app.zip)= 8a80fb7b66de660d2c913abe320fd7abbb0803c8
</pre>

### TenFourFox FPR11

<pre>
RIPEMD160(TenFourFoxDebug-FPR11.app.zip)= 4db9646436141010c1fb26cdec935ce07046a8f5
RIPEMD160(TenFourFoxG3-FPR11.app.zip)= 20d470a4d7a998e564cb77bb7a1d45d18b7a272c
RIPEMD160(TenFourFox7400-FPR11.app.zip)= 17dfb5d9f748add5bf8209f9949805a38582d5eb
RIPEMD160(TenFourFox7450-FPR11.app.zip)= f1d9f34be5d056120f93c53b7fd2d542a948a27c
RIPEMD160(TenFourFoxG5-FPR11.app.zip)= 541f5b689214322b3328fb5a13d5135c19f6281d
</pre>

## Unstable release hashes

### TenFourFox FPR12b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR12b1.app.zip)= e9dab07ade581bde5b458f1e52c319ecc2c56089
RIPEMD160(TenFourFoxG3-FPR12b1.app.zip)= ad7a29b194583677c16d432c24bae247de4f1344
RIPEMD160(TenFourFox7400-FPR12b1.app.zip)= 8042c2757f636535f1aa9de44931292018e2f011
RIPEMD160(TenFourFox7450-FPR12b1.app.zip)= 4186f66a23f40dcbf6b011001ae1c155d6395512
RIPEMD160(TenFourFoxG5-FPR12b1.app.zip)= 5d2a2c3b1a85040aaebd611eed712d070fde6015
</pre>

### TenFourFox FPR11b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR11b1.app.zip)= b20de4780ebd4e34ee790ea0dc418a4e8b665951
RIPEMD160(TenFourFoxG3-FPR11b1.app.zip)= 07cd56ccb78b71db5476a36ee2ee0e6b50debab0
RIPEMD160(TenFourFox7400-FPR11b1.app.zip)= aa6027ee4a224d9e0e18963f9cc13e803061819d
RIPEMD160(TenFourFox7450-FPR11b1.app.zip)= cfb9489420c77b63d453e52510e325a41b9d5cbd
RIPEMD160(TenFourFoxG5-FPR11b1.app.zip)= e8d0d3b3f532cee10b06aba5ad5f9a507d1c86a2
</pre>

