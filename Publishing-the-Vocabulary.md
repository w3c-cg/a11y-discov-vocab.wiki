This page details the process for publishing a new version of the vocabulary. Only the Working Group chairs and editors of the vocabular are allowed to publish new versions.

Note: Publishing a new version requires that you have a local copy of the repository on your computer and a git client. GitHub Desktop provides a fairly easy interface to manage files if you're new to working with GitHub repositories. After installing, you can download a local copy of this repository by going to "Code" tab and clicking on the green "Code" button in the options at the top of the page. Select the "Open with GitHub Desktop" option to begin the process.

## Update the Publication Dates

Make sure that the publication dates and URLs in the respec metadata match the last publication and current publication dates. The following fields need to be updated before exporting:

- previousPublishDate needs to be set to the date the vocabulary was last published otherwise the link to the document will be incorrect
- thisVersion needs the date in the URL changed to the date you are publishing the document

## Export the Vocabulary

The first step in publishing a new version of the vocabulary is to export a static version of the file from the Respec tool:

1. If you plan to publish the same day, go to the URL: https://w3c.github.io/a11y-discov-vocab/?specStatus=CG-FINAL
2. If you intend to publish on a future date, go to the URL: https://w3c.github.io/a11y-discov-vocab/?specStatus=CG-FINAL&publishDate=YYYY-MM-DD (filling in the numeric date for the placeholder letters YYYY-MM-DD)
3. Check that Respec does not report any errors or warnings (there will be a yellow or red circle with a number in it beside the "Respec" box at the top right of the document). Fix all issues before continuing.
4. Run the link checker on the document using the following URL: http://validator.w3.org/checklink?uri=https%3A%2F%2Flabs.w3.org%2Fspec-generator%2F%3Ftype%3Drespec%26url%3Dhttps%3A%2F%2Fw3c.github.io%2Fa11y-discov-vocab%2F%3FspecStatus%3DCG-FINAL&hide_type=all&depth=&check=Check Fix any broken links before continuing (redirect warnings can be ignored).
5. From the URL you opened in step 1 or 2, click on the "Respec" box in the top right corner and select the "Export" option from the drop-down menu.
6. Choose "HTML" from the list of export options.

Depending on your browser settings, the exported HTML may download automatically to a default downloads directory or you may be prompted to save the file manually.

## Commit the New Version

1. Create a fork of the [cg-reports repository](https://github.com/w3c/cg-reports) if you do not already have one. If you have a fork already, open a pull request to merge any recent updates from the source repository.
2. Create a new branch in your fork. (The name does not matter but a useful convention is vocabulary-yyyymmdd)
3. Pull the latest updates from the branch to your local machine and switch to the branch created in the previous step.
4. Create a new directory under /a11y-discov-vocab in your cg-reports fork. Give it the name /CG-FINAL-vocabulary-yyyymmdd 
5. Locate the exported HTML file on your file system.
6. Copy the file to the directory in step 5 and rename it index.html
7. Using your git client, commit the file back to the repository.
8. Go to the [cg-reports repository](https://github.com/w3c/cg-reports) and open a new pull request from your fork (github should recognize you've made a commit to your fork and offer a link to open the PR for you).

Once the pull request is merged, the new vocabulary will be live. The last step is to update the /latest/index.html file in a11y-discov-vocab repository. Update the URL in the header script to match the date of the new release and commit the change (no need to open a pull request). This will ensure that anyone following the latest link gets to updated version.

NOTE:
To publish the crosswalk, follow the same steps as above but make sure that URLs and file names refer to the crosswalk and not the vocabulary.

You can also publish both documents in the same pull request to cg-reports; you do not have to create separate pull requests for each. Just commit the files to the same branch and then open a pull request.