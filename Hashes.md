**If there is not a padlock icon in the address bar or the address is not `https://github.com`, then this document could have been tampered with in-transit. Please verify that your browser securely accessed this document before using the hashes below.**

## How to verify a TenFourFox package

If you are downloading TenFourFox on a hostile or insecure network where data could be tampered with, or just want to make sure it downloaded correctly before filing a trouble ticket, you can certify your download with the hashes below.

To check the hash for your file, download it from SourceForge, but do not decompress it. Start `Terminal.app` (located in the `Utilities` folder within the `/Applications` folder). At the prompt, type (but do not press RETURN yet):

    openssl dgst -ripemd160 

Drag the `.zip` file you downloaded into the Terminal window. Its path will be added to the command. Now press RETURN in the Terminal window. You should see a result like this:

    RIPEMD160(TenFourFox7450-31.2.0.app.zip)= e6637dff473f68d2b4a4b6b920c70183d8658dea

Verify it in the table below (make sure you are looking at the right version and filename). If this matches, you can be very confident that your browser was downloaded correctly and was not tampered with during transit. You can continue with decompressing and installing it at this point.

Only the last two versions are displayed. You should always use the most current version if you are in a security-sensitive situation.

## Stable release hashes

### TenFourFox 38.6.0

<pre>
RIPEMD160(TenFourFoxG3-38.6.0.app.zip)= 5d2acb3eee1465f10fb6dc61c0a0aea58714b324
RIPEMD160(TenFourFox7400-38.6.0.app.zip)= 54ca0260de9e5aad49aab54c364e268d67a98466
RIPEMD160(TenFourFox7450-38.6.0.app.zip)= aa9bd9218ec469248744c0e3f34af62beaaa6eda
RIPEMD160(TenFourFoxG5-38.6.0.app.zip)= 45da0da759a2c15ce7ff66132387ab26b1c8a386
RIPEMD160(TenFourFox38E-changesets-20160119.zip)= 36e4de484b6f179d8ee14d1085d0763433f59c5d
</pre>

### TenFourFox 38.5.0

<pre>
RIPEMD160(TenFourFoxG3-38.5.0.app.zip)= 7854cdbbf2aa5d37fff4c4ea2644c98ec242a2c7
RIPEMD160(TenFourFox7400-38.5.0.app.zip)= 99d57b21ddc78322f458e89b14c93343620136e5
RIPEMD160(TenFourFox7450-38.5.0.app.zip)= db36007d7e7d61e1b9fa119f25a493896ef4149b
RIPEMD160(TenFourFoxG5-38.5.0.app.zip)= 7aab0a6adcb013bd1d0499ac177c48d748cb38e1
RIPEMD160(TenFourFox38E-changesets-20151210.zip)= 1f0d2e287a56e4d9ce55a949f26b6a11da893eb6
</pre>

## Unstable release hashes

There are no current unstable releases as of this writing.