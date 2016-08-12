This project is made up of lots of sub-repos. You can modify it in several ways.

This workflow adds a patch to a contrib module and adds that to the project’s make file.

To find the version being used for the module you’ll patch, check the make file: 
https://github.com/thinkshout/cafb-dc-campaign/blob/master/drupal-org.make

Replace the module created in your site build by running something like this (gets the 1.1 version of redhen_campaign):
git clone --branch 7.x-1.1 https://git.drupal.org/project/redhen_campaign.git

Write your code and test it.

Create an issue on the project on drupal.org.

Create a patch.
git diff > [issue-description]-[issue-number]-[comment-number].patch

Upload your patch.

Back in your Projects/cafb-dc-campaign folder, add the patch to drupal-org.make.

Rebuild the project with the patches.

Check the modified make file into our GitHub project.

Test that everything is there.

Deploy.

Test that everything is there on dev.

Deploy to test.

Test that everything is there on test.

Send to client for review.