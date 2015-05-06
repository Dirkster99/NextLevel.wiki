# Overview

The page contains a workflow description for generating a DacPac file with SQL Server Management Studio.

Follow these steps to verify the problem:
1. Create a demo databases using the SQL Scripts for TITAN and INTERFACE in this Wiki
2. Right click on a database and select _*Tasks>Extract Data-tier Appliction...*_ and follow the screenshots shown at the bottom of this page.

# Issue

The DacPac file is not created because some references to non-existing database objects cannot be resolved.

## Error Message
	TITLE: Microsoft SQL Server Management Studio
	------------------------------
	
	Validation of the schema model for data package failed.
	Error SQL71562: Error validating element [dbo].[proc_PurchaseHistory]: Procedure: [dbo].[proc_PurchaseHistory] has an unresolved reference to object [MOON].[TITAN].[dbo].[proc_PurchaseHistory]. External references are not supported when creating a package from this platform.
	Error SQL71562: Error validating element [dbo].[proc_PurchaseHistory]: Procedure: [dbo].[proc_PurchaseHistory] has an unresolved reference to object [SUN].[TITAN].[dbo].[proc_PurchaseHistory1]. External references are not supported when creating a package from this platform.
	Error SQL71562: Error validating element [dbo].[proc_SalesHistory]: Procedure: [dbo].[proc_SalesHistory] has an unresolved reference to object [SUN].[TITAN].[dbo].[proc_PurchaseHistory]. External references are not supported when creating a package from this platform.
	Error SQL71562: Error validating element [dbo].[proc_ShopPerformance]: Procedure: [dbo].[proc_ShopPerformance] has an unresolved reference to object [HERCULES].[dbo].[SHOPS]. External references are not supported when creating a package from this platform.
	Error SQL71562: Error validating element [dbo].[SALES_TRIG_I]: Trigger: [dbo].[SALES_TRIG_I] has an unresolved reference to object [HERCULES].[dbo].[SHOPS]. External references are not supported when creating a package from this platform.
	 (Microsoft.SqlServer.Dac)
	
	------------------------------
	BUTTONS:
	
	OK
	------------------------------

# Question

1. Is it possible to generate DacPac files with incomplete references to non-existing objects?
2. How are references to database objects in other databases (on other servers) are handled in this context?

![](https://github.com/Dirkster99/NextLevel/blob/master/00%20Create%20DAC%20File/Extract_DacPac_File.png)

![](https://github.com/Dirkster99/NextLevel/blob/master/00%20Create%20DAC%20File/Extract_DacPac_File_1.png)


