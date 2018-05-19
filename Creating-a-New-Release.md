# Introduction

You should follow this SOP each time a new release is created. Before moving on, please ensure that you are familiar with [Semantic Versioning](https://semver.org/).

# Process

1. Check that all CI tests are passing for the `development` branch. You can do this by checking the `README.md` that is rendered on the main repository page.

2. Download the experimental build that the `development` branch CI produces, ensure that all functionality works. It should be the top item labelled "Draft" on [the releases page](https://github.com/stjude/sjcloud-data-transfer-app/releases).

3. Merge the `development` branch into `master`. **Note**: ensure that the commit message reads "Merge branch 'development' for vX.X.X".

   ```bash
   git checkout master
   git merge development --no-ff
   git push origin master
   ```

4. Wait until the CI finishes processing the `master` branch for both Windows and Unix. If it does not, triage.

5. Create a new release on [the releases page](https://github.com/stjude/sjcloud-data-transfer-app/releases). You should look at all of the commits since the last version and fill in the description for the release with this skeleton. Note that specific pull requests and issues should be referred to here if applicable. See older release pages for examples.

   ```
   **New Features**

   - Item #1 (#X)
   - Item #2 (#X)
   - Item #3 (#X)

   **Improvments**

   - Item #1 (#X)
   - Item #2 (#X)
   - Item #3 (#X)

   **Bug Fixes**

   - Item #1 (#X)
   - Item #2 (#X)
   - Item #3 (#X)
   ```


6. On a Mac **that has a St. Jude Developer certificate**, clone the master branch and build the repo for both Mac and Linux. *Note*: if you do not have a St. Jude Developer certificate, talk to the project manager to get one.

   ```bash
   git clone -b master git@github.com:stjude/sjcloud-data-transfer-app.git --depth 1
   cd sjcloud-data-transfer-app/
   yarn install
   yarn dist:build-mac
   yarn dist:build-linux
   ```

7. Upload the assets under `dist/` to the draft release.

8. On a Windows machine **with the St. Jude singing certificate**, clone the master branch and build the repo for Windows. *Note*: if you do not have the St. Jude Developer signing certificate, talk to the project manager.

   ```bash
   git clone -b master git@github.com:stjude/sjcloud-data-transfer-app.git --depth 1
   cd sjcloud-data-transfer-app/
   yarn install
   yarn dist:build-win
   ```

9. Sign the Windows binary that was produced in `dist/` using `signtool.exe`. You can use [this guide](https://www.digicert.com/code-signing/signcode-signtool-command-line.htm).

10. Upload the assets under `dist/` to the draft release.

11. Make the release public.

12. Checkout the development branch, bump the repository by a minor number, and commit changes.

   ```bash
   git checkout development
   gulp bump:minor
   git push origin development
   ```