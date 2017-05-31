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

### TenFourFox 45.9.0

<pre>
RIPEMD160(TenFourFoxG3-45.9.0.app.zip)= be9644e0927b4a3bf2f6503354674fbad3895412
RIPEMD160(TenFourFox7400-45.9.0.app.zip)= c368588453786b05e9d4dd69422fe946ba21e9e5
RIPEMD160(TenFourFox7450-45.9.0.app.zip)= 6f9547c6460d4a83df3dffacdb724bb54e6bc13e
RIPEMD160(TenFourFoxG5-45.9.0.app.zip)= 09b8d4ae3f53ee005d0c7a6ee3950f1ac33b3083
RIPEMD160(TenFourFox45E-changesets-20170416.zip)= e8e260e26f3faedacdafdb32e15ff2e212f7f7d6
</pre>

### TenFourFox 45.8.0

<pre>
RIPEMD160(TenFourFoxG3-45.8.0.app.zip)= 7ea5b7e8cb880227b2dd8dcb7f17201fc4aedc3e
RIPEMD160(TenFourFox7400-45.8.0.app.zip)= 86ebfbed22faf40582d82824c76fbd34136113ae
RIPEMD160(TenFourFox7450-45.8.0.app.zip)= 39a944c66fd90dab3de0794438cc837deb3c22bd
RIPEMD160(TenFourFoxG5-45.8.0.app.zip)= a568c31b3ca1e781ff3f4a8e6ccc067db72e1ca5
RIPEMD160(TenFourFox45E-changesets-20170303.zip)= 4179e31590fcf9b8fb1a15f59787c13f91d6885e
</pre>

## Unstable release hashes

### TenFourFox FPR1b1

<pre>
RIPEMD160(TenFourFoxG3-FPR1b1.app.zip)= 3ef4aa52e695c676f17e680ba63952683f16f382
RIPEMD160(TenFourFox7400-FPR1b1.app.zip)= 1e54850d94f65e4a4dfeda1b162f16694e476105
RIPEMD160(TenFourFox7450-FPR1b1.app.zip)= b352a0f0bad1405472e6123bc21ac81ff67e5384
RIPEMD160(TenFourFoxG5-FPR1b1.app.zip)= 3d005bffa7cf4f825d602d322eddee7a1d636117
</pre>

### TenFourFox 45.9.0b1

<pre>
RIPEMD160(TenFourFoxG3-45.9.0b1.app.zip)= cfb17211f4db75277cb52114043ec0d472db4f1e
RIPEMD160(TenFourFox7400-45.9.0b1.app.zip)= 7cf54b993d8d6016ba180b48ba458dea07ca4223
RIPEMD160(TenFourFox7450-45.9.0b1.app.zip)= d0dec65ac1688f46f1cfb20565f7865cdfa1c277
RIPEMD160(TenFourFoxG5-45.9.0b1.app.zip)= c749fcccc9155a2e838755905e515b700f9b1395
RIPEMD160(TenFourFox45E-changesets-20170325.zip)= aaf06082e06672f131d4da78c03575cff2b72897
</pre>

