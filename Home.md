## Current Status

redhen_raiser distro (Drupal 7). Maintenance client.

## Site Build Info

* [Notes](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/notes/1245698)
* [Budget Docs](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/notes/1234217)

## Build Team

* Gabe (Team Lead)
* David, Lev (Backend)
* Eric (Frontend, Design)
* Alex M (PM)

## Hosting

* [Dev](https://dev-dc-campaign.pantheonsite.io/)
* [Test](https://test-dc-campaign.pantheonsite.io/)
* https://give.capitalareafoodbank.org/

## Issue Tracking

[Redbooth Tasks](https://redbooth.com/a/index.html?utm_medium=notify_task&utm_source=instantnotification#!/projects/1139851/tasks)

## Deploying Code  
Note: it is a good practice to run backups before deploying.

    cd ~/projects/cafb-dc-campaign;git pull;./scripts/deploy.sh

Note that blanket features reverting is NOT a good idea: Redhen Raiser features are meant to live in overridden states. Review each feature for each deploy to see which parts of which Raiser features should be reverted.

Review and not which of these should be reverted and make a deployment list. Example:

1. drush rr
1. drush updb
1. drush cc all
1. revert redhen_raiser_defaults 
1. revert redhen_raiser_campaigns -- ONLY info, field_group, field_instance 
1. revert dc_campaign_core_permissions 
1. revert dc_campaign_social_login

## Installation Notes

Clone into `projects` folder, install to `~/Sites/`:

    cd ~/projects
    git clone git@github.com:thinkshout/cafb-dc-campaign.git
    cd cafb-dc-campaign
    composer update
    ./scripts/build.sh ~/Sites/dc-campaign

Download db and files from [production](https://dashboard.pantheon.io/sites/308a884d-477e-45e0-b3aa-1f5cc90eb30a#live/backups/backup-log)

Install the db by opening Sequel Pro, creating a `dc-campaign` db, importing the live db, then truncating all of the cache_* tables. 

```
TRUNCATE TABLE cache;
TRUNCATE TABLE cache_block;
TRUNCATE TABLE cache_bootstrap;
TRUNCATE TABLE cache_field;
TRUNCATE TABLE cache_filter;
TRUNCATE TABLE cache_form;
TRUNCATE TABLE cache_image;
TRUNCATE TABLE cache_menu;
TRUNCATE TABLE cache_page;
TRUNCATE TABLE cache_path;
TRUNCATE TABLE cache_token;
TRUNCATE TABLE cache_update;
```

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

You can then visit your Campaign, click the "Manage Donations" tab, then click "Settings". Make sure donations are enabled. This will enable you to process test payments using the CC# 4222222222222220 (the other values (date, etc) don't matter).

## Git Setup
Work takes place from `~/Sites/dc-campaign/sites/all/`

Work that belongs in the Redhen Raiser distribution takes place in `~/Sites/dc-campaign/profiles/redhen_raiser/`
Note that git will show changes that were made by any patches being applied to Redhen Raiser by the DC Campaign build.

With a distro, a custom site, and several modules we maintain in play, deciding where and how to deploy code is tricky. The [patch workflow](https://github.com/thinkshout/cafb-dc-campaign/wiki/Patch-workflow) allows you to modify the code for this project without changing it for every project (though it could be added later).

## Front-end Setup  
Theme directory is at:  
`~/Sites/dc-campaign/sites/all/themes/custom/cafb_dc/`

To get Sass running, `cd` to that directory and run `bundle`  
Thereafter, you only need to run this command:  
`cd ~/Sites/dc-campaign/sites/all/themes/custom/cafb_dc/;rake serve;`

## Site structure notes

Manage and create Campaigns: `admin/content/redhen_campaign`  
Manage Campaign Pages/Fundraisers: `admin/content/redhen_campaign_page`  
Create Campaign types: `admin/structure/redhen/campaign_types`  
Create Campaign page types: `admin/structure/redhen/page_types`