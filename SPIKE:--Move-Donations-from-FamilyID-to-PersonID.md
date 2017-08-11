# Synopsis
Donations are currently tracked by the giving family.  This causes difficulty with IRS reporting of donations made by members living in the same household, but filing taxes separately.

# Related Issues
* [#336](../issues/336)
* [#612](../issues/612)
* [#1993](../issues/1993)
* [#2563](../issues/2563)
* [#2585](../issues/2585)
* [#2972](../issues/2972)

# Tables Affected:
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