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

### TenFourFox FPR17

<pre>
RIPEMD160(TenFourFoxDebug-FPR17.app.zip)= 4f1dea9c9e88573c428a9683150819a1293ec851
RIPEMD160(TenFourFoxG3-FPR17.app.zip)= 4cccf6a49c4ccb0b64bfc13464a2dd3e489f7861
RIPEMD160(TenFourFox7400-FPR17.app.zip)= 8e73ba320bff3cf77d91165adf0a7b5a47f8ed83
RIPEMD160(TenFourFox7450-FPR17.app.zip)= 58e44afe7aa55cc3d58d745df0a13fe9bac625b8
RIPEMD160(TenFourFoxG5-FPR17.app.zip)= 1817efec5d049948f767c583bebb36fa709ad2c3
</pre>

### TenFourFox FPR16 SPR1

<pre>
RIPEMD160(TenFourFoxDebug-FPR16.1.app.zip)= a96120bca341552029239e4382022e5d02091ea1
RIPEMD160(TenFourFoxG3-FPR16.1.app.zip)= 3285b51d0d71fc7ee137fb71246dfb177062283c
RIPEMD160(TenFourFox7400-FPR16.1.app.zip)= 3dd2ddfdabdbc12dd1820a2500f5d508f6c3124a
RIPEMD160(TenFourFox7450-FPR16.1,app.zip)= e4e10518ddf5632aa33f8a9f7c50884ca246b755
RIPEMD160(TenFourFoxG5-FPR16.1.app.zip)= 2a1065c7bc14c447762d046a5f3c52095bba3620
</pre>

## Unstable release hashes

### TenFourFox FPR18b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR18b1.app.zip)= 736150847b73f3355d8a9604d28c4128361e4f5e
RIPEMD160(TenFourFoxG3-FPR18b1.app.zip)= 880f6a17ff69bee58ce7fae00cebf92dd682a37b
RIPEMD160(TenFourFox7400-FPR18b1.app.zip)= c370efb500daad337e7bc6c0614129665242acc3
RIPEMD160(TenFourFox7450-FPR18b1.app.zip)= 6d76746591e2e3bbb3327bfb520dd4a40223fde9
RIPEMD160(TenFourFoxG5-FPR18b1.app.zip)= 4be46c098134de07c87c4d45f0fa3926bf285353
</pre>

### TenFourFox FPR17b1

<pre>
RIPEMD160(TenFourFoxDebug-FPR17b1.app.zip)= 91e1e6b7f274b6720c2e51b6b4cbd9af7abd19db
RIPEMD160(TenFourFoxG3-FPR17b1.app.zip)= 8af4f6ce728a59cd926546271ed06e067b35f33b
RIPEMD160(TenFourFox7400-FPR17b1.app.zip)= 29ae30cf941d76eb35b34dc5fed6f67088cb0109
RIPEMD160(TenFourFox7450-FPR17b1.app.zip)= 12ce1d9e3b9b5d9d3fd5f6678908aa5310f4e8f3
RIPEMD160(TenFourFoxG5-FPR17b1.app.zip)= 99875e28cded4f5a35e230bbf20159897d8865f6
</pre>