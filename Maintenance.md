When you are planning to maintain eTraxis (e.g. for its upgrade, for database backup, etc) you can inform your users about planned maintenance outage with options described below.

##### MAINTENANCE_BANNER

Visibility of maintenance notice banner. Possible values are:

```
0 — banner is not displayed
1 — banner is displayed
```

##### MAINTENANCE_START_DATE / MAINTENANCE_START_TIME

_(these options are ignored when banner is turned off)_

Start of planned maintenance period. Date must be in format of YYYY-MM-DD. Time must be in format of HH:MM (24-hours).

##### MAINTENANCE_FINISH_DATE / MAINTENANCE_FINISH_TIME

_(these options are ignored when banner is turned off)_

End of planned maintenance period. Date must be in format of YYYY-MM-DD. Time must be in format of HH:MM (24-hours).
