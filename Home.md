## Current Status

redhen_raiser distro (Drupal 7). Maintenance client.

## Site Build Info

* [Notes](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/notes/1245698)
* [Budget Docs](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/notes/1234217)

## Build Team

* Gabe (Team Lead)
* David, Lev (Backend)
* Eric (Frontend)
* Alex M (PM)
* Josh (Design/UX)

## Hosting

* [Dev](https://dev-dc-campaign.pantheonsite.io/)
* [Test](https://test-dc-campaign.pantheonsite.io/)
* https://www.capitalareafoodbank.org/

## Issue Tracking

[Redbooth Tasks](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/tasks)

## Deploying Code  
Note: it is a good practice to run backups before deploying.

    `cd ~/projects/PROJECTAME;git pull;./scripts/deploy.sh`  

## Installation Notes

Clone into `projects` folder, install to `~/Sites/`:

    cd ~/projects
    git clone git@github.com:thinkshout/cafb-dc-campaign.git
    cd cafb-dc-campaign

At this point, you need to edit `settings/config.sh`. Change line 4 to be:
    
    PROJECT=cafb-dc-campaign

Save this, then run:

    composer update
    ./scripts/build.sh ~/Sites/cafb-dc-campaign

Download db and files from [production](https://dashboard.pantheon.io/sites/308a884d-477e-45e0-b3aa-1f5cc90eb30a#live/backups/backup-log)

Install the db by opening Sequel Pro, creating a `cafb-dc-campaign` db,  
importing the live db, then truncating all of the cache_* tables. 

Install the files by unzipping the file download and copying them  
to `~/Sites/cafb-dc-campaign/sites/default/files`, then run:  

    chmod -R 777 ~/Sites/cafb-dc-campaign/sites/default/files

You will then have to run `/updates.php` to get the latest module updates:

    drush updb
    
Log in: drush uli

Disable cache and JS/CSS file aggregation   
at http://cafb-dc-campaign.dev/admin/config/development/performance

## Front-end Setup  
Theme directory is at:  
`~/Sites/cafb-dc-campaign/profiles/redhen_raiser/themes/custom/raiser/`

To get Sass running, `cd` to that directory and run `bundle`  
Thereafter, you only need to run this command:  
`cd ~/Sites/cafb-dc-campaign/profiles/redhen_raiser/themes/custom/raiser/;rake serve;`


