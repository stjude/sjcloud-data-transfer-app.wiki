# Introduction

You should follow this SOP each time a new release is created. Before moving on, please ensure that you are familiar with [Semantic Versioning](https://semver.org/).

# Process

1. Check that all CI tests are passing for the `development` branch. You can do this by checking the `README.md` that is rendered on the main repository page.

2. Download the experimental build that the `development` branch CI produces, ensure that all functionality works. It should be the top item labelled "Draft" on [the releases page](https://github.com/stjude/sjcloud-data-transfer-app/releases).

3. **On the development branch**, update the `README.md` with any changes needed to accompany the new version. Every release should at least include changes to the new version numbers in the table at the top. The commit message should read "Updated README.md to account for version change from vX.X.X => vY.Y.Y".

4. Merge the `development` branch into `master`. **Note**: ensure that the commit message reads "Merge branch 'development' for vX.X.X".

   ```bash
   git checkout master
   git merge development --no-ff
   git push origin master
   ```

5. Wait until the CI finishes processing the `master` branch for both Windows and Unix. If it does not, triage.

6. Locate the draft release that has been created by CI for the current version being cut on [the releases page](https://github.com/stjude/sjcloud-data-transfer-app/releases). 

7. Remove all of the assets that have been uploaded previously, as none of these have been signed with developer certificates.

8. Update the description for the draft release. You should look at all of the commits since the last version and fill in the description for the release with this skeleton. Note that specific pull requests and issues should be referred to here if applicable. See older release pages for examples.

   ```
   **New Features**

   - Item #1 (#X)
   - Item #2 (#X)
   - Item #3 (#X)

   **Improvements**

   - Item #1 (#X)
   - Item #2 (#X)
   - Item #3 (#X)

   **Bug Fixes**

   - Item #1 (#X)
   - Item #2 (#X)
   - Item #3 (#X)
   ```


9. On a Mac **that has a St. Jude Developer certificate**, clone the master branch and build the repo for both Mac and Linux. *Note*: if you do not have a St. Jude Developer certificate, talk to the project manager to get one.

   ```bash
   git clone -b master git@github.com:stjude/sjcloud-data-transfer-app.git
   cd sjcloud-data-transfer-app/
   npm install
   gulp compile
   npm run dist:build-mac
   npm run dist:build-linux
   ```

10. Upload the assets under `dist/` to the draft release. The .zip file is required for AutoUpdate.

11. On a Windows machine **with the St. Jude singing certificate**, clone the master branch and build the repo for Windows. *Note*: if you do not have the St. Jude Developer signing certificate, talk to the project manager.

   ```bash
   git clone -b master git@github.com:stjude/sjcloud-data-transfer-app.git
   cd sjcloud-data-transfer-app/
   npm install
   gulp compile
   npm run dist:build-win
   ```

12. Sign the Windows binary that was produced in `dist/` using `signtool.exe`. You can use [this guide](https://www.digicert.com/code-signing/signcode-signtool-command-line.htm). Run `signtool sign /tr http://timestamp.digicert.com /td sha256 /fd sha256 /a "c:\path\to\file.exe"` in Command Prompt with the key inserted. The password to the key can be found on the Secret Server.

13. Upload the assets under `dist/` to the draft release.

14. Make the release public.

15. Merge the changes from `master` into `development` to ensure that we have a solid base to work on and that any outstanding bug-fix changes are pulled in.

   ```bash
   git checkout development
   git merge master --no-ff
   ```

16. **On the development branch**, bump the repository by a minor number, and commit changes.

   ```bash
   gulp bump:minor
   git push origin development
   ```