This set of commands can be used to make a new signing key.  You should run this, and use the results in a new GitHub Environment, named "sign".

The contents of the file `public.pgp` should go into the variable named "PUBLIC_KEY".  This is not used by the workflow, but is good to have in a semi-convenient place.

The contents of the file `private.pgp` should go into the **secret** named "PRIVATE_KEY".

Here's the script:

```
export GNUPGHOME=$(mktemp -d)
echo "Using temporary directory $GNUPGHOME: You should delete this later."
gpg --batch --generate-key <<EOF
%echo Generating key
Key-Type: RSA
Key-Length: 4096
Subkey-Type: RSA
Subkey-Length: 4096
Name-Real: docker-image-cleanup signing key
Name-Email: srcc-support@stanford.edu
Expire-Date: 0
%no-protection
%commit
%echo Key Generation Complete
EOF
gpg --output "${GNUPGHOME}/private.pgp" --armor --export-secret-key srcc-support@stanford.edu
gpg --output "${GNUPGHOME}/public.pgp" --armor --export srcc-support@stanford.edu
echo "Here is your key information, including key ID:"
gpg --list-secret-keys --keyid-format long srcc-support@stanford.edu | head -1
echo "Public key is at ${GNUPGHOME}/private.pgp"
echo "Private key is at ${GNUPGHOME}/private.pgp"
echo "REMEMBER TO WIPE ALL OF ${GNUPGHOME} !"
```