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

### TenFourFox 45.8.0

<pre>
RIPEMD160(TenFourFoxG3-45.8.0.app.zip)= 7ea5b7e8cb880227b2dd8dcb7f17201fc4aedc3e
RIPEMD160(TenFourFox7400-45.8.0.app.zip)= 86ebfbed22faf40582d82824c76fbd34136113ae
RIPEMD160(TenFourFox7450-45.8.0.app.zip)= 39a944c66fd90dab3de0794438cc837deb3c22bd
RIPEMD160(TenFourFoxG5-45.8.0.app.zip)= a568c31b3ca1e781ff3f4a8e6ccc067db72e1ca5
RIPEMD160(TenFourFox45E-changesets-20170303.zip)= 4179e31590fcf9b8fb1a15f59787c13f91d6885e
</pre>

### TenFourFox 45.7.0

<pre>
RIPEMD160(TenFourFoxG3-45.7.0.app.zip)= 89fb8e8a2e75648b28724ba2bb4400a6368dd6d5
RIPEMD160(TenFourFox7400-45.7.0.app.zip)= 05ec7cca0a4dbbda09adb4e34740b9f15367e0bd
RIPEMD160(TenFourFox7450-45.7.0.app.zip)= cec3bdda8a025a84d92fe8523a5c675c1e6aae71
RIPEMD160(TenFourFoxG5-45.7.0.app.zip)= e20bd75d866bb33eb16ed7009d25ffd07637d074
RIPEMD160(TenFourFox45E-changesets-20170119.zip)= c04374b403ff6aaf7ca90847b852715ef308aafe
</pre>

### TenFourFox 45.6.0

<pre>
RIPEMD160(TenFourFoxG3-45.6.0.app.zip)= 4605badc733356ecc05cc443bf16335e6a657dac
RIPEMD160(TenFourFox7400-45.6.0.app.zip)= 2556c342bef65407fce74d77c8fb53c69e94e904
RIPEMD160(TenFourFox7450-45.6.0.app.zip)= b865841da31dabb3a4c77747e388c1ab943d3147
RIPEMD160(TenFourFoxG5-45.6.0.app.zip)= 9a48e24698beacc2255dd2b2a5fd1b41cdbe6db1
RIPEMD160(TenFourFox45E-changesets-20161209.zip)= d0580161027b2a08f734686923a2d6828b3d5c72
</pre>

## Unstable release hashes

### TenFourFox 45.8.0b1

<pre>
RIPEMD160(TenFourFoxG3-45.8.0b1.app.zip)= adffe80e9f9eef1f63367d67d90d2c0b2dcbac43
RIPEMD160(TenFourFox7400-45.8.0b1.app.zip)= c5f0b64926dbc4e56d6782e1ff053c892208412d
RIPEMD160(TenFourFox7450-45.8.0b1.app.zip)= b1ec1597cfaa0626939f4474d0522272f3359cb3
RIPEMD160(TenFourFoxG5-45.8.0b1.app.zip)= e1c3796d64385bf937dc61a4dd066a61e1135e33
RIPEMD160(TenFourFox45E-changesets-20170221.zip)= 006d48cfc50a512833080c93a9f189630866b5e1
</pre>

### TenFourFox 45.6.0b1

<pre>
RIPEMD160(TenFourFoxG3-45.6.0b1.app.zip)= c357baa857b960c1c33afabb453c1a286301c45b
RIPEMD160(TenFourFox7400-45.6.0b1.app.zip)= e9da6bf5c083e6e6e1aa50001c4474b6d914b82b
RIPEMD160(TenFourFox7450-45.6.0b1.app.zip)= d606f5e6072fd509b0d30c0eeb954ba1dca643a3
RIPEMD160(TenFourFoxG5-45.6.0b1.app.zip)= 021bbc9f3465352911268ea6f7662a268a8ad066
RIPEMD160(TenFourFox45E-changesets-20161201.zip)= 9f3ba2a33b7800ce7b203a2d4b51fa2053b206e0
</pre>

