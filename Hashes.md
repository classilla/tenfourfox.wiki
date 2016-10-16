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

### TenFourFox 45.4.0

<pre>
RIPEMD160(TenFourFoxG3-45.4.0.app.zip)= a6b7502945d03410eb34686566d77c56f885d4d7
RIPEMD160(TenFourFox7400-45.4.0.app.zip)= 9754c35f9628f82f3cd706fc75ce8e2dd1352ed1
RIPEMD160(TenFourFox7450-45.4.0.app.zip)= ae059e527414a05aae8ae1a8d0e67687029a9a69
RIPEMD160(TenFourFoxG5-45.4.0.app.zip)= 2af5e69898b67da64f1e04c7017378642fdbd1e7
RIPEMD160(TenFourFox45E-changesets-20160908.zip)= 9a514a097693c962b2f69be732d174b0689c4243
</pre>

### TenFourFox 38.10.0

<pre>
RIPEMD160(TenFourFoxG3-38.10.0.app.zip)= 78c0567fd6ecdf41947fff9132807a765459d84a
RIPEMD160(TenFourFox7400-38.10.0.app.zip)= 9182a6f3a604462bdb091c44a3384b0e37d08d8a
RIPEMD160(TenFourFox7450-38.10.0.app.zip)= dda467f19e73af53919b43d89b6402e091ca3540
RIPEMD160(TenFourFoxG5-38.10.0.app.zip)= 31cba300666eac64699e3fda0ba3c066cd6cde22
RIPEMD160(TenFourFox38E-changesets-20160731.zip)= fcad6eab047e0207a09a296681c62d9d675667db
</pre>

## Unstable release hashes

### TenFourFox 45.5.0b2

<pre>
RIPEMD160(TenFourFoxG3-45.5.0b2.app.zip)= 5015a8aeb108c31b8a1a81d6a1ef3765f2fa0b0a
RIPEMD160(TenFourFox7400-45.5.0b2.app.zip)= 9af95cbb7ad5569ef7858251bed435827a94bba4
RIPEMD160(TenFourFox7450-45.5.0b2.app.zip)= 76f6de402496c5539f229de67fdc3f587e38e486
RIPEMD160(TenFourFoxG5-45.5.0b2.app.zip)= 6e5011cdd042ed222f37a665d8ecc239633e186a
RIPEMD160(TenFourFox45E-changesets-20161015.zip)= ea7bce12c1e98d459d901f11be1b37b9ceccd590
</pre>

### TenFourFox 45.5.0b1

<pre>
RIPEMD160(TenFourFoxG3-45.5.0b1.app.zip)= 75a41146686605240978f9fe4d9d6be9890e65c1
RIPEMD160(TenFourFox7400-45.5.0b1.app.zip)= a413a503da91c0619bbb5e084b0eaf302e842880
RIPEMD160(TenFourFox7450-45.5.0b1.app.zip)= c484dc04626b40f363302ebfb2009945b70a1140
RIPEMD160(TenFourFoxG5-45.5.0b1.app.zip)= c6b4739f3530fd075b01d2a3e441f1f28bc1f3fc
RIPEMD160(TenFourFox45E-changesets-20160923.zip)= 0a31ecfecb91b35e0efe3911e1598a2b0d676555
</pre>

