### Instructions to Exclude Binary Files from Pull Requests

To prevent binary files (like `.pyc` or others) from being included in commits and pull requests, follow the detailed steps below:

---

#### 1. **Create or Update `.gitignore` File**
   - Ensure that your project has a `.gitignore` file in the root directory. If it doesn't exist, create one.
   - Add the following lines to exclude binary files and compiled Python files:

     ```
     # Ignore compiled Python files
     *.pyc
     __pycache__/

     # Ignore other binary files (if applicable)
     *.bin
     *.swp
     *.class
     ```

   - Save the file.

---

#### 2. **Remove Already Tracked Binary Files**
   If binary files have already been added to the repository, they need to be removed from tracking.

   Run the following commands in the terminal:
   ```bash
   # Remove all compiled files from Git's index
   git rm -r --cached *.pyc
   git rm -r --cached __pycache__/

   # Commit the changes
   git commit -m "Remove binary files from the repository"

   # Push the changes to the remote repository
   git push
   ```

---

#### 3. **Add a Pre-Commit Hook (Optional)**
   To prevent accidental inclusion of binary files in future commits, you can add a pre-commit hook.

   - Navigate to the `.git/hooks` directory and create a new file named `pre-commit`:
     ```bash
     touch .git/hooks/pre-commit
     chmod +x .git/hooks/pre-commit
     ```

   - Add the following content to the `pre-commit` file:
     ```bash
     #!/bin/bash

     # Check for binary files in staged changes
     if git diff --cached --name-only | grep -q '\.pyc\|__pycache__'; then
         echo "Binary files or compiled Python files are not allowed in commits."
         echo "Please remove them before committing."
         exit 1
     fi
     ```

   - This will block commits containing `.pyc` or `__pycache__` files.

---

#### 4. **Share your knowledge through the Team**
   - Share these instructions with all team members to ensure consistency.
   - Remind team to:
     - Regularly update their `.gitignore` file.
     - Avoid committing compiled or binary files.

---

#### 5. **Verify the Changes**
   After implementing these steps, ensure that the changes work as intended:
   - Test the `.gitignore` by creating a `.pyc` file and checking that `git status` doesn’t list it.
   - Try committing a `.pyc` file to confirm the pre-commit hook blocks it.

---

#### 6. **Reiterate Best Practices**
   - Always review staged changes before committing using:
     ```bash
     git status
     git diff --cached
     ```
   - Use `git add` carefully to avoid including unnecessary files.

