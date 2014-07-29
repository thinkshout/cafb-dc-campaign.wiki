Distribution: redhen_raiser
Instance for cafb_dc: dc_campaign

_(unclear on how we resolve this distinction: do all instances of a distribution just have the same profile name?)_

### Donation handling:
**Donation**  
We will use a standard redhen_donation workflow using Commerce for transaction processing and redhen_contact records for tracking donors. The Donations will have these added fields:  
* **Page** - Entity reference pointing to the Page entity which led to this donation.
* **Campaign** - Entity reference point to the campaign under which this donation, and it's page, fall. (_note that this may be redundant in cases where a Page value exists, but that value will not always exist so cleaner to populate a field here_)  
Soft credit can be derived from the Page value. We may want to display the "soft credit" contact on Donation displays, though.

**Donor**  
Donors will be represented by Redhen Contacts, which will be connected to Users. Donor contact records will have a 'type' of "Donor" and receive only the "Authenticated User" role. This allows them to log in to the site, update their contact info, and see past donations. Any authenticated user may also create a Donation Page for a campaign if desired.

Once an Authenticated user creates their first Donation Page, they become a "Fundraiser" RedHen contact type. (_a new role seems superfluous here_).

**Donation Page**
Donation Pages are a custom entity type. These can be created by any authenticated user. They contain a collection of display fields and structural properties. The Display fields include body, image, banner, etc, and are configurable using field API. The structural properties are:  
* **Campaign** - Entity reference pointing to the campaign which this page is a part of. Required.
* **Creator** - Reference to the User who created this Page.
* **Team Page** - Reference to another 'parent' donation page, categorizing this campaign page as a sub-page.
* **Page Type** - 'Team' or 'Individual' are the only options. Team pages can have child pages, Individual pages cannot. Note that a 'Team' type page can have a "Team Page" parent reference, creating additional levels of descending parentage.

**Campaign Page**
Custom entity type which represents the overall Campaign. Includes fields that can be customized with the field UI for 'content' display. Can only be created by Site Editors, a manually-controlled Role. Includes structural properties:
* **Goal** - The fundraising goal
* **Start/End Dates**  

**Update**
This is a simple Content Type with a reference to a Campaign. It can be created by Site Editors. ALTERNATIVE: This has a reference to a Page and can be created by Fundraisers, who can only select their own Pages to connect it to.

Questions:  
* Can "Update" content items be associated with individual pages, or are they always Campaign-level?
* Campaigns actually seem relatively simple: perhaps we can just use a taxonomy with a couple of fields for this, and have an entity reference to a "primary" Page that provides the 'content' to display? This makes some sense considering how similar the display for the Page and Campaign are. Then again, we may want these looks to diverge in the future and that's easier if Campaign is its own Entity type.