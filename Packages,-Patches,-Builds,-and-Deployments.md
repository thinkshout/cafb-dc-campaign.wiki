The CAFB-DC Campaign site is built on top of Redhen Raiser. As a result, the makefiles and build/deploy scripts are a little bit more complicated than standard ThinkShout Drupal 7 sites. Read through this page carefully before working on the site: it will give you a clear idea where your work should go, and how you should incorporate your work into a deployment.

## Makefiles, Modules, and Installation 

Like most of our D7 projects, the cafb-dc-campaign repo contains a drupal-org.make file and a drupal-org-core.make file. Unlike other projects, those files are not operational on their own. What these files contain is modifications to the makefiles provided by the redhen_raiser distro. The build scripts have been tweaked to account for this. When running the build script for this site, here's what happens:

- The dc-campaign makefile announces that it wants a copy of redhen_raiser, which drush make downloads for us
- redhen_raiser has makefiles. drush make loads those up. They contain a huge list of modules: the bulk of the site configuration.
- the dc-campaign makefile tacks on patches and additional modules to the raiser installation: that's what the rest of those makefiles IS.
- the dc-campaign "core.make" file overrides the redhen_raiser core.make file. (if you need to update core for DC-Campaign to the latest version of Drops, do it in the dc-campaign repo!)
- redhen_raiser is a distro, which means it's an install profile. All of the Raiser stuff goes into the new site at /profiles/redhen_raiser
- Extra modules provided for dc-campaign by the makefile, or by inclusion in the dc-campaign repo (custom modules), are placed in /sites/all
- If the site installer runs, it should be run with the "redhen_raiser" install profile
- As part of the installation, redhen_raiser is built to look for a module called "redhen_raiser_custom_config". If it finds this module, it enables it.
- dc-campaign contains a custom module with that name, so it automatically gets enabled by the install profile. This is how dc-campaign ties in its own module dependencies to the redhen_raiser profile.

Essentially, you have a fully functional distro (redhen raiser) that is modified by patches and modules dictated by the dc_campaign build scripts and custom modules.

## Patching
This means that if you want to apply a patch to a module, the easiest thing to do is to apply it in the makefile in the dc-campaign repo: you can patch stuff in Raiser this way!

If it is a patch that should be applied to Redhen Raiser in general, you can submit a patch for the Raiser makefile in the Raiser issue queue, then reference THAT patch in the dc-campaign makefile as a patch for Raiser.

Alternately, you could commit the change to the Redhen Raiser repo, and change the dc-campaign makefile to point to the Redhen Raiser commit that contains the patch. This approach is not recommended.

## Where to Work
On a normal TS D7 project, most of your work will be in the project root's custom modules directory: ```/profiles/PROJECTNAME/modules/custom```

Sometimes, you will submit a patch to a contributed module, and put that patch into your makefile. That's the same here, basically! The difference is that any custom work you do for the dc-campaign project goes into ```sites/all/modules/custom```. Another difference is that it is much more likely you will want to put your work into a contributed module (or distro!). In fact, you may need to make a feature-based change that impacts a distro, meaning you'll need to submit those changes as a patch or commit them directly to the distro. Other likely places you might want to commit code to contrib: redhen_campaign; redhen; redhen_donation.

This can all feel like a hassle. It's really not that bad. You know how to submit patches to contrib projects. You know how to roll those patches into your makefiles. The challenge with this project is figuring out if your changes belong in the core distro (Raiser) or if you just need them for the CAFB-DC site (this repo). Don't be afraid to consult with other team members to sort out where your work should go.