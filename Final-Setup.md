# Here is the setup guide for bad-boy-binaries

## Requirements
- gcc
- bash
- C
- ssh capabilities
- escalated privileges on the victim
## Getting Started
1. Setup the account **piddy** on the harvester server.

```
sudo useradd pdiddy
sudo usermod -a -G harvester pdiddy

```
2. Verify that the pdiddy account is completely limited in permissions and make the account accessible without a password

3. Compile the binaries
 
**OPTIONAL: run junkmybinaries.sh on the compiled binaries to perform low level obfuscation**
```
Make all
```
4. Move the binaries and the **implant.sh** file to the target.

5. Run the **./implant** script.

Thats it! From there, everything should be done.

