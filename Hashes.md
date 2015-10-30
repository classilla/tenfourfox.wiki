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

### TenFourFox 38.4.0

<pre>
RIPEMD160(TenFourFoxG3-38.4.0.app.zip)= afc2996804765b50c32a219fccdb9daae9babf0d
RIPEMD160(TenFourFox7400-38.4.0.app.zip)= a495990d2c5f749324037efda39ab46a7c1f1b07
RIPEMD160(TenFourFox7450-38.4.0.app.zip)= 322b7266e071f4f5aa87409810704a90f427e908
RIPEMD160(TenFourFoxG5-38.4.0.app.zip)= 208fd197d099356de2b9586d484fd834d189ca23
RIPEMD160(TenFourFox38E-changesets-20151029.zip)= c70397a034d83f2b8aa4578503f08fc6710a8847
</pre>

### TenFourFox 38.3.0

<pre>
RIPEMD160(TenFourFoxG3-38.3.0.app.zip)= 21a2b4b4169c36de2c371900c8eda6e526b6b6f9
RIPEMD160(TenFourFox7400-38.3.0.app.zip)= 6652f310c4a8a82fdb0a542acf586aca6771021b
RIPEMD160(TenFourFox7450-38.3.0.app.zip)= 769e795fab63ea355e240b9d7a32a6481dc8d752
RIPEMD160(TenFourFoxG5-38.3.0.app.zip)= 30a618866566cdf645da4bb929d75ddda6f4bfd8
RIPEMD160(TenFourFox38E-changesets-20150917.zip)= ca16e49b633710733326c1d5c09966328ef33abc
</pre>

## Unstable release hashes

There are no current unstable releases as of this writing.