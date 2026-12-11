ArabHype Shop - Paper 1.21.11

This is the plugin source project, not a prebuilt JAR.

Build online with GitHub Actions (no Termux needed):
1. Create a new GitHub repository.
2. Upload all files and folders from this ZIP into the repository root.
3. Open the repository's Actions tab.
4. Select "Build ArabHypeShop" and press "Run workflow" (or wait for the automatic build after upload/push).
5. Open the completed workflow run and download the artifact named "ArabHypeShop-JAR".
6. Extract the downloaded artifact ZIP. It contains ArabHypeShop-1.0.0.jar.
7. Upload that JAR into the server's plugins folder and restart the Paper server.

Requirements:
- Paper 1.21.11 and Java 21.
- Vault installed and an economy provider registered through Vault.
- plugin.yml currently declares dependencies named Vault and ArabHypeSmp. Confirm that your economy plugin's exact plugin name is ArabHypeSmp; otherwise update the dependency name to match its plugin.yml.

If the build fails, open the workflow run and copy the first Maven error from the log.
