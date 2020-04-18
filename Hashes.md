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

### TenFourFox FPR21

<pre>
RIPEMD160(TenFourFoxDebug-FPR21.app.zip)= 007d4e1d35e4ff834bc88f187f19a225cf8abb74
RIPEMD160(TenFourFoxG3-FPR21.app.zip)= 6c098665f0b636731a1da2dddf51e182773a5731
RIPEMD160(TenFourFox7400-FPR21.app.zip)= 092377b1db380638b9e620c074ad8585cb1ac92a
RIPEMD160(TenFourFox7450-FPR21.app.zip)= 3ddb5519a5edb9c9ffad2dfc7a6d3a706e7772f5
RIPEMD160(TenFourFoxG5-FPR21.app.zip)= e38413b1b5232d4481dfa4ae4fdd5d4b4aaf633c
</pre>

### TenFourFox FPR20

<pre>
RIPEMD160(TenFourFoxDebug-FPR20.app.zip)= 588331adde17ba87ea7d733088c61fb2e46d580c
RIPEMD160(TenFourFoxG3-FPR20.app.zip)= c23461476792862304944571d6b2666c7975077c
RIPEMD160(TenFourFox7400-FPR20.app.zip)= 3d29e811719eba8ce0f64afe3968ac7abac045a6
RIPEMD160(TenFourFox7450-FPR20.app.zip)= 490366f1080286e981b97ecfb4aad7e02a357471
RIPEMD160(TenFourFoxG5-FPR20.app.zip)= fffe7eaebeece75ab6c5342775f2a926550aa7db
</pre>

## Unstable release hashes

### TenFourFox FPR22b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR22b1.app.zip)= 38a12eb8571a0350d200a014a8e4a9a28c19df17
RIPEMD160(TenFourFoxG3-FPR22b1.app.zip)= fc3030342ee2fd9357bc1412f766abd977f96f55
RIPEMD160(TenFourFox7400-FPR22b1.app.zip)= 0d8d2f0e283701f023bf936849b3192fa5da3aa1
RIPEMD160(TenFourFox7450-FPR22b1.app.zip)= 6116fe35285629f244ca77f8bc4289a604e698b5
RIPEMD160(TenFourFoxG5-FPR22b1.app.zip)= 89a8c1978a52b7775b86ab7852e3f5c7dc585a5e
</pre>

### TenFourFox FPR21b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR21b1.app.zip)= 263b0e74d8eb1c521e6f02897c90ac175385d192
RIPEMD160(TenFourFoxG3-FPR21b1.app.zip)= 68dae64f74c464646e89601b8f6c0dfa52b5b036
RIPEMD160(TenFourFox7400-FPR21b1.app.zip)= 24e2966adc8b4739078868e918f86ef69aa99e53
RIPEMD160(TenFourFox7450-FPR21b1.app.zip)= 3ac9220bb0ff968431bc1852804e63ee8833070b
RIPEMD160(TenFourFoxG5-FPR21b1.app.zip)= 38a2664ba3e705b4b85047ca08865cc71aa95bb3
</pre>

