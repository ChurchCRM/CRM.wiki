# Synopsis
Donations are currently tracked by the giving family.  This causes difficulty with IRS reporting of donations made by members living in the same household, but filing taxes separately.

# Success Criteria
* All pledges (past and future) are assigned to a person, not a family
* Tax reports are updated to reflect individuals, not families
* A Family Giving report is created to show a family's total giving
* PledgeEditor is updated to allow person entry, not family entry
* FamilyView is updated to display family's total giving across all members
* PersonView is updated to display the person's giving (borrow logic from existing FamilyView)
* Split-Fund donations remain intact (i.e. a single payment can be split between multiple donation funds)
* All donation database interactions are handled via the ORM.  All Legacy SQL Concatenated strings are removed.
* Permissions are respected
   - Only members with bFinance, or self are able to see donations.


# Related Issues
* [#336](../issues/336)
* [#612](../issues/612)
* [#1993](../issues/1993)
* [#2563](../issues/2563)
* [#2585](../issues/2585)
* [#2972](../issues/2972)

# Related Tables:
* autopayment_aut
* deposit_dep
* donationfund_fun
* egive_egv
* family_fam
* person_per
* pledge_plg

# Pages Affected
* eGive.php
* SelectDelete.php
* ZeroGivers.php
* VotingMembers.php
* TaxReport.php
* ReminderReport.php
* PledgeSummary.php
* FamilyPledgeSummary.php
* CanvassReports.php
* AdvancedDeposit.php
* PledgeEditor.php
* PledgeDetails.php
* PledgeDelete.php
* Functions.php
* CanvassUtilities.php
* FamilyView.php
* FinancialService.php
* FinancialReports.php


# ORM Models Affected
* Family
* Person
* Pledge
* Deposit
* DonationFund

# Pain Points
* pledge_plg uses "groupkey" to "group" split pledges across different funds.  This key includes the family id.  Will need a migration script to update these group keys.
   -  GroupKey is a string concatenation of ```$methodSpecificID.'|'.$uniqueNum.'|'.$famID.'|'.$fundIDs.'|'.$date;``` as defined in https://github.com/ChurchCRM/CRM/blob/master/src/Include/Functions.php#L1873
*  This database migration will be complex, and possibly beyond what's reasonable within MySQL.  A PHP-based upgrade script will probably be necessary.  Tracking in [#2983](../issues/2983)


# Plan

## Upgrade Script
1. Add new column (plg_PerID) to pledge_plg table after plg_FamID
1. Iterate through each pledge
   1. Lookup family, Identify Head of Household per_perID
      * If no plg_FamId, leave plg_PerID blank to indicate Anonymous donation
      * If no HOH, create new person in family "Default"
   1. Store HOH PerID in plg_PerID
1. Remove column plg_FamID 