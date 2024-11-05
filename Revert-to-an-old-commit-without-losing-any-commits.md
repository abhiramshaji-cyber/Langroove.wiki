### I'm using the branch translation-api and commit ID 847150955a102f456f296141a5ff5111009ebadb for this example,


1. **Switch to the `translation-api` branch**:
   ```bash
   git checkout translation-api
   ```

2. **Reset to the desired commit ID in mixed mode**, which will keep the changes as unstaged:
   ```bash
   git reset 847150955a102f456f296141a5ff5111009ebadb
   ```

3. **Stage all the changes** to prepare for a new commit:
   ```bash
   git add .
   ```

4. **Commit the changes** as a new commit:
   ```bash
   git commit -m "Revert to the state of commit 847150955a102f456f296141a5ff5111009ebadb"
   ```

5. **Push the changes to the remote repository**:
   ```bash
   git push origin translation-api
   ```

This will ensure you’re working on the correct branch and that the reset is applied there.