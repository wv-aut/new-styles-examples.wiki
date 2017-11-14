Welcome to the new-styles-examples wiki!

- Each agency has one local development branch with the naming conventions COUNTRY CODE (2 LETTERS) – AGENCY (3 LETTERS) – DEVELOPMENT (FFW: de-ffw-development, Zensations: at-zen-development)
- There will be an additional staging environment for each main local agency: STAGE-DE and STAGE-AT set up within the next days. The local development branch can be pushed into this environments for testing purposes. 
Please do not push any feature and hotfix branches into our repository
- If working on WV core, core developers (currently Zensations and FFW) has to liaise with all other core developers to not create conflicts. The available communication channels are Slack (worldvision-dev owned by FFW) and Jira (World Vision owned by FFW)
- Currently there is no automated integration and regression testing. Enough time for UAT has to be taken into account.
- Until thorough automated tests are being set up, pull-requests into the integration branch has to be done on Wednesday the week before the new release is being deployed to production.
On Thursday, all pull-requests are being reviewed and merged and deployed to STAGE for UAT.
