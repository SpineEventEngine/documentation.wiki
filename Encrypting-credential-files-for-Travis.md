<br>

> This page is kept for the historical reasons.<br> 
> We no longer use Travis.<br> 
> The builds are performed using GitHub Actions.


***

This page is step by step instructions made after [Travis documentation](https://docs.travis-ci.com/user/encrypting-files/) for using encrypting files in builds.

# Step 1. Update tools

Update Ruby:

```bash
sudo gem update --system
```

If you're under macOS, make sure you have XCode command line utilities:

```bash
xcode-select --install
```

# Step 2. Install Travis command line tool

```bash
sudo gem install -n /usr/local/bin travis
```

If you are under macOS and get `ERROR: Failed to build gem native extension.`, make sure that you have XCode command line utilities.

Omitting `-n /usr/local/bin` under macOS may result in the following error:

```
ERROR:  While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /usr/bin directory.
```

If you're lucky the following command should give you the version information:

```bash
travis version
```

Please pay attention to the console output. You may get something like:

```
Ignoring eventmachine-1.2.7 because its extensions are not built. Try: gem pristine eventmachine --version 1.2.7
Ignoring http_parser.rb-0.6.0 because its extensions are not built. Try: gem pristine http_parser.rb --version 0.6.0
Ignoring nokogiri-1.8.4 because its extensions are not built. Try: gem pristine nokogiri --version 1.8.4
```

If you do, run the commands like:

```bash
sudo gem pristine eventmachine --version 1.2.7
```
... to build missing components.

# Step 4. Edit the files

You know the drill.

# Step 5. Archive the credential files

```bash
tar -cf credentials.tar credentials.properties deploy_key_rsa gcs-auth-key.json cloudrepo.properties
```

# Step 4. Login to Travis
```bash
travis login --com
```
Use your credentials for GitHub, and have the Authenticator app open on your phone for entering the two-factor auth. code.

# Step 6. Encrypt the `credentials.tar` file

IMPORTANT: Don't forget the `--pro` flag.

```bash
$ travis encrypt-file credentials.tar --pro
```

The `--pro` flag MUST be set because now we all use the same `travis-ci.com` site. Previously, the flag differentiated open-source projects served by `travis-ci.org` site from closed-source project repositories.

_Do not_ use the `--add` flag. The command line utility does strange things to your file. One of them is that you'd lose comments.

# Step 7. Update `.travis.yml`
Copy the console output starting from `openssl` into the the place of `.travis.yml` where similar instruction already present, overwriting this instruction.

# Step 8. Check in changes

Make sure that `*.properties` and other secret files are mentioned in `.gitignore`, and hence are NOT included into your commit.

Your commit should have two files:
  1. `travis.yml` with updated line starting with `- openssl`
  2. `credentials.tar.enc`
