SmartCollector
=====

#### Dependencies

-   [smartmontools](http://sourceforge.net/apps/trac/smartmontools/wiki)

#### Options

 *  [Generic Options](Configuration)
 * devices - device regex to collect stats on

#### Example Output

All keys are prefixed with nodes.hostname by default

```
disk1.201-Soft_Read_Error_Rate
disk1.230-Head_Amplitude
disk1.242-Total_LBAs_Read
disk1.12-Power_Cycle_Count
disk1.241-Total_LBAs_Written
disk1.187-Reported_Uncorrect
disk1.174-Unknown_Attribute
disk1.231-Temperature_Celsius
disk1.172-Unknown_Attribute
disk1.5-Reallocated_Sector_Ct
disk1.196-Reallocated_Event_Count
disk1.171-Unknown_Attribute
disk1.194-Temperature_Celsius
disk1.1-Raw_Read_Error_Rate
disk1.195-Hardware_ECC_Recovered
disk1.182-Erase_Fail_Count_Total
disk1.204-Soft_ECC_Correction
disk1.233-Media_Wearout_Indicator
disk1.177-Wear_Leveling_Count
disk1.234-Unknown_Attribute
disk1.9-Power_On_Hours
disk1.181-Program_Fail_Cnt_Total
```
