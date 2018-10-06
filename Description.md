This script deploys a biztalk MSI built using BTDF, through standard BTDF steps as follows:
- Takes a backup of the existing version of biztalk app, if any, MSI and bindings into a specified backup dir
- Undeploys the existing version, if any, of biztalk app
- Uninstalls existing version of biztalk app, if any
- Installs the new version of biztalk MSI created using BTDF
- Deploys the new installed version of biztalk using BTDF

This script was originally developed for Biztalk 2013 R2 and BTDF Release 5.6 (Release Candidate), but the develop branch of this repository has migrated to BizTalk 2016 and BTDF 5.7.

See the [Getting Started](https://github.com/eloekset/publish-btdfBiztalkApplication/wiki/Getting-Started) guide to learn how to use this PowerShell module.
