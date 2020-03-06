* ~~Allow locking/unlocking of keys with a password~~
* Allow exporting/importing of keys/secrets to/from a file using tar
* Allow exporting process to lock keys with a different password or set of public keys (enables sharing keys with team without unlocking your own keys)
* Allow using encrypted keys (never storing the key in plaintext on disk) using ssh-agent, which then in turn can be used by encpass.sh to decrypt a key in memory. Requires the encpass.sh shell script to have programmatic interaction with ssh-agent.
* Allow using pass (https://www.passwordstore.org/) as an optional backend password store for encpass.sh. (Map to pass equivalent commands where there is overlap).  See issue [#10](https://github.com/ahnick/encpass.sh/issues/10).
* Implement a backend extension system.
  * This will override the default openssl/local filesystem implementation with a new implementation specified by a new backend extension script named encpass-<backend>.sh
  * Official backends will be stored in the main repo under the /backends directory
  * One .encpass directory will be tied to exactly one backend in order to prevent confusion about which system a particular encpass setup is talking to.  If you want to use multiple encpass backends on a local machine then the user will simply change the ENCPASS_HOME_DIR environment variable to point to a new location that contains the new backend.
  * The indication of which backend a .encpass directory is tied to will be held in a hidden file within the .encpass directory called ".backend".
  * The .backend file will contain the name of the backend system
  * encpass.sh will expect a backend script file to exist on the local path named "encpass-<backend>.sh" that it can invoke when passed commands
  * backend extensions can override existing encpass.sh commands and functions or add new ones
  * To set the backend of .encpass directory call the following command:
    * encpass.sh backend <backend_name>
  * If a backend already exists then prompt whether or not to overwrite it.  The default behavior should be NOT to overwrite it as it will make accessing secrets that have been created under this .encpass directory already inaccessible.  Possibly force user to remove all secrets in order to change?
  * Proposed backends:
    * keybase
    * pass
    * keepassxc
    * gpg/local filesystem
* Add commandline support for management.  The following syntax (example commands are planned):
  * ~~encpass.sh lock (Locks all keys with a password)~~
  * encpass.sh lock *.sh (Locks keys for labels ending in .sh with a password) 
  * encpass.sh lock -k=~/.ssh/id_rsa.pub test.sh (locks key for the label test.sh with a public key)
  * ~~encpass.sh unlock (Prompts for a password and then unlocks all keys, if some keys were locked with different passwords then it will unlock those keys that it is able to and list the ones it was not able to unlock)~~
  * encpass.sh unlock *.sh (Prompts for a password and then unlocks keys for labels ending in .sh)
  * encpass.sh unlock -k *.sh (Uses an agent (ssh-agent initially) to unlock the keys for labels ending in .sh)
  * encpass.sh keygen -k=~/.ssh/id_rsa.pub test.sh (Generate a new AES 256 bit key that is itself encrypted by a specific public key, this is the same as locking with a key except it is done from the start)
  * encpass.sh keygen -k=alice.pub,bob.pub test.sh (Generate a new AES 256 bit key that is itself encrypted by multiple public keys this is the same as locking with a multiple public keys except it is done from the start)
  * encpass.sh keygen -p test.sh (Generate a new AES 256 bit key that is itself encrypted with a password, this is the same as locking with a password except it is done from the start)
  * encpass.sh export test.sh test.tar
  * encpass.sh export *.sh all_scripts.tar (support wildcards in export)
  * encpass.sh export * everything.tar (export all labels)
  * encpass.sh import test.tar (Import the archive and overlay onto .encpass directory, do not overwrite)
  * encpass.sh import -f test.tar (Import archive into .encpass and overwrite if it exists)
  * ~~encpass.sh show test.sh password (Show the secret named password for the label test.sh)~~
  * ~~encpass.sh add test.sh password (Add a secret named password to the label test.sh)~~
  * ~~encpass.sh add *.sh password (Add a secret named password to all labels with the .sh extension)~~
  * ~~encpass.sh update test.sh password (Update a secret named password the label test.sh)~~ 
  * ~~encpass.sh update *.sh password (Update a secret named pasword to all labels with the .sh extension)~~
  * ~~encpass.sh remove test.sh (Remove the label test.sh, it's key, and all secrets that belong to it, prompt for  confirmation)~~
  * ~~encpass.sh remove -f test.sh (Remove the label test.sh, it's key, and all secrets that belong to it, force removal without prompt)~~
  * ~~encpass.sh remove test.sh password (Remove the secret named password from the test.sh label)~~
  * ~~encpass.sh remove -f test.sh password (Remove the secret named password from the test.sh label, force removal without prompt)~~
  * ~~encpass.sh remove -f * (Remove all keys and secrets from encpass, force removal without prompt)~~
  * ~~encpass.sh ls (List all labels stored in encpass)~~
  * ~~encpass.sh ls *.sh (List all secrets for labels ending in .sh)~~
  * ~~encpass.sh ls test.sh (List all secrets for the label test.sh)~~