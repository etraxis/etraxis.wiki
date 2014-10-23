## What does it mean — "eTraxis"?

"eTraxis" is acronym with initialism of "extensible tracking system".

***

## I have installed eTraxis, but get a blank page (or page with error message) on start up.

The most popular reason is misconfiguration of PHP (e.g. some required extensions are missing), or of eTraxis (e.g. path to application is not valid). Please check your configuration via self diagnosis page — just replace "/records/index.php" in your URL with "/diag/index.php", and fix all displayed failures.

If nothing did help, feel free to contact me at "[Feedback & Support](https://forum.etraxis.com/)" forum.

***

## I have successfully installed eTraxis, but don't know username & password.

Just enter "root" as username, with blank password.

***

## I have successfully installed eTraxis, but don't see "Create" button. What should I do now?

You have to configure at least one template. In few words, it consists of few following steps:

1. Create necessary accounts.
1. Create new project.
1. Create groups in the project and add required accounts to these groups, as needed.
1. Create new template in the project, and set up permissions on this template for your groups.
1. Create required states inside the template.
1. Set transitions between created states.
1. Create required fields for any of your states.

These steps are also described in details in "[Configure a workflow in 10 steps](Configure-a-workflow-in-10-steps)" chapter.

***

## I have configured a template, but still don't see "Create" button.

Please double check the following:

1. Project must be "active" (not "suspended").
1. Template must be "active" (not "locked").
1. Template must have at least one state of "Intermediate" type, which has to be marked as "Initial".
1. User must have permissions to create record using this template (be a member of at least one group, allowed to create such records).

***

## I granted permission to view records of my template to required group, but its members can't see any of the records I've created associated with that template.

When new user is created, he gets two predefined filters — "All assigned on me" and "All created by me". First filter shows only records, that are currently assigned on the user. Second one shows only opened records, created by this user. Both filters are activated by default, so any new user sees only records, which are assigned on him, or were created by him and are not closed yet.

Probably your users do not see records you have created because these records are just filtered out. Please check the filters enabled.

***

## I can see that ID is composed for a prefix + 3 digits number. Is 999 the limit for the amount of records?

No, record ID is regular 32 bits integer (or even 64 bits, depending on your platform), and can grow up to 2^31 (or 2^63 relatively). Three digits with leading zeros is only a decoration; when you reach 1000, the ID will be visually expanded. So, the rule of composing ID is to show "at least 3 digits", not "exact 3 ones".
