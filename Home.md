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
* https://give.capitalareafoodbank.org/

## Issue Tracking

[Redbooth Tasks](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/tasks)

## Deploying Code  
Note: it is a good practice to run backups before deploying.

    cd ~/projects/cafb-dc-campaign;git pull;./scripts/deploy.sh

## Installation Notes

Clone into `projects` folder, install to `~/Sites/`:

    cd ~/projects
    git clone git@github.com:thinkshout/cafb-dc-campaign.git
    cd cafb-dc-campaign

At this point, you need to edit `settings/config.sh`. Change line 4 to be:
    
    PROJECT=dc-campaign

Save this, then run:

    composer update
    ./scripts/build.sh ~/Sites/dc-campaign

Download db and files from [production](https://dashboard.pantheon.io/sites/308a884d-477e-45e0-b3aa-1f5cc90eb30a#live/backups/backup-log)

Install the db by opening Sequel Pro, creating a `dc-campaign` db, importing the live db, then truncating all of the cache_* tables. 

You will then need to edit `/sites/default/settings.php`, changing line 215 from `$databases = array();` to: 

	$databases = array (
	  'default' =>
	  array (
	    'default' =>
	    array (
	      'database' => 'dc-campaign',
	      'username' => 'root',
	      'password' => 'root',
	      'host' => 'localhost',
	      'port' => '',
	      'driver' => 'mysql',
	      'prefix' => '',
	    ),
	  ),
	);

Install the files by unzipping the file download and copying them to `~/Sites/dc-campaign/sites/default/files`, then run:  

    chmod -R 777 ~/Sites/dc-campaign/sites/default/files

You will then have to run `/updates.php` to get the latest module updates:

    cd ~/Sites/dc-campaign/;drush updb
    
Log in: drush uli

Disable cache and JS/CSS file aggregation   
at http://dc-campaign.dev/admin/config/development/performance

Go to `admin/commerce/config/payment-methods` and enable the "iATS Payments: Credit card payment" processor if needed, then edit the Action in this rule and set the Agent Code/Password both to "TEST88".

## Git Setup

The installed site will not have a Git repo associated with it, so you will have to add the project repo, then move the appropriate files:

	cd ~/Sites/dc-campaign/sites/all/
	git clone git@github.com:thinkshout/cafb-dc-campaign.git
	mv cafb-dc-campaign/.git .
	mv cafb-dc-campaign/.gitignore .
	mv cafb-dc-campaign/settings .
	mv cafb-dc-campaign/README.md .
	mv cafb-dc-campaign/composer.* .
	mv cafb-dc-campaign/drupal-org* .
	rm -rf cafb-dc-campaign

All work will then take place from `~/Sites/dc-campaign/sites/all/`

## Front-end Setup  
Theme directory is at:  
`~/Sites/dc-campaign/sites/all/themes/custom/raiser/`

To get Sass running, `cd` to that directory and run `bundle`  
Thereafter, you only need to run this command:  
`cd ~/Sites/dc-campaign/sites/all/themes/custom/raiser/;rake serve;`

## Site structure notes

Manage and create Campaigns: `admin/content/redhen_campaign`  
Manage Campaign Pages/Fundraisers: `admin/content/redhen_campaign_page`  
Create Campaign types: `admin/structure/redhen/campaign_types`  
Create Campaign page types: `admin/structure/redhen/page_types`