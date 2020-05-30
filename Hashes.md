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

### TenFourFox FPR23

<pre>
RIPEMD160(TenFourFoxDebug-FPR23.app.zip)= 03f515195083c41a21d1885d8cc96c73e1a7318a
RIPEMD160(TenFourFoxG3-FPR23.app.zip)= 059d5e02c0991ae687cc68c0219e805a6f534ae1
RIPEMD160(TenFourFox7400-FPR23.app.zip)= 34ce3e01ab132e48a14bcc04e97088fc96057161
RIPEMD160(TenFourFox7450-FPR23.app.zip)= f130ffe8a02725a0186b0b75ed09b4e3fb016834
RIPEMD160(TenFourFoxG5-FPR23.app.zip)= 132380301836cddf5a61fec4cfb41e18f94c70f2
</pre>

### TenFourFox FPR22

<pre>
RIPEMD160(TenFourFoxDebug-FPR22.app.zip)= eeee8c1521cc70bf0486cdc3a25d5e56391d65f5
RIPEMD160(TenFourFoxG3-FPR22.app.zip)= 37e78b3c2bc8efbabadfd9c37fbb33a292ecf9fd
RIPEMD160(TenFourFox7400-FPR22.app.zip)= 06d6918a41dc961c2f7c112a72486a6184b06d9d
RIPEMD160(TenFourFox7450-FPR22.app.zip)= 901f2c8ad3c5af102af2b33a0bb9062b1ff4b108
RIPEMD160(TenFourFoxG5-FPR22.app.zip)= 264666bfbd1a0b2851afabff2b8723319cc81da1
</pre>

## Unstable release hashes

### TenFourFox FPR23b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR23b1.app.zip)= 51a5945459b6605e982c876ac562c8ffbe1cec73
RIPEMD160(TenFourFoxG3-FPR23b1.app.zip)= 6d888aaaab3a5df310336949ef1951511db5b653
RIPEMD160(TenFourFox7400-FPR23b1.app.zip)= afd42bfb0beaf152a0c95187c53f3e453448ea4b
RIPEMD160(TenFourFox7450-FPR23b1.app.zip)= fcb3f9c458dd560186a615db5030c2b3fa79ec08
RIPEMD160(TenFourFoxG5-FPR23b1.app.zip)= 02b522bd8876976b39f5bff94665a859816cfbe6
</pre>

### TenFourFox FPR22b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR22b1.app.zip)= 38a12eb8571a0350d200a014a8e4a9a28c19df17
RIPEMD160(TenFourFoxG3-FPR22b1.app.zip)= fc3030342ee2fd9357bc1412f766abd977f96f55
RIPEMD160(TenFourFox7400-FPR22b1.app.zip)= 0d8d2f0e283701f023bf936849b3192fa5da3aa1
RIPEMD160(TenFourFox7450-FPR22b1.app.zip)= 6116fe35285629f244ca77f8bc4289a604e698b5
RIPEMD160(TenFourFoxG5-FPR22b1.app.zip)= 89a8c1978a52b7775b86ab7852e3f5c7dc585a5e
</pre>

