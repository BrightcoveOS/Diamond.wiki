SmartCollector
=====

Collect data from S.M.A.R.T.'s attribute reporting.

#### Dependencies

 * [smartmontools](http://sourceforge.net/apps/trac/smartmontools/wiki)

#### Options

 * [Generic Options](Configuration)
 * bin: The path to the smartctl binary
 * byte_unit: Default numeric output(s)
 * sudo_cmd: Path to sudo
 * use_sudo: Use sudo?
 * enabled: Enable collecting these metrics
 * devices: device regex to collect stats on

#### Example Output

```
servers.hostname.sda.Calibration_Retry_Count 0
servers.hostname.sda.Current_Pending_Sector 0
servers.hostname.sda.Load_Cycle_Count 2
servers.hostname.sda.Multi_Zone_Error_Rate 0
servers.hostname.sda.Offline_Uncorrectable 0
servers.hostname.sda.Power-Off_Retract_Count 5
servers.hostname.sda.Power_Cycle_Count 7
servers.hostname.sda.Power_On_Hours 6827
servers.hostname.sda.Raw_Read_Error_Rate 0
servers.hostname.sda.Reallocated_Event_Count 0
servers.hostname.sda.Reallocated_Sector_Ct 0
servers.hostname.sda.Seek_Error_Rate 0
servers.hostname.sda.Spin_Retry_Count 0
servers.hostname.sda.Spin_Up_Time 3991
servers.hostname.sda.Start_Stop_Count 8
servers.hostname.sda.Temperature_Celsius 28
servers.hostname.sda.UDMA_CRC_Error_Count 0
```

