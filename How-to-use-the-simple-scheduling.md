#### simple scheduling is able to schedule a job at the given time during the specified period.

for example: 

you want to switch on the irrigation pump from 07:00-12:00 for two minutes during the period between 2016/11/01 and 2016/12/31.
   
   select the Irrigation pump first and then 

   * fill the start date with 2016/11/01
   * fill the stop date with 2016/12/31
   * fill hour:minute with 07:00
   * fill working duration with 2 mins
   * choose an appropriate timezone: here we use VN for Vietnam
   * and press ok

If it is ok, a two minutes schedule will be run on every 07:00 has been set.

Due to we need to switch on the pump from 07:00-12:00 so we need to add schedules for
08:00, 09:00, 10:00, 11:00, 12:00 one bye one.


### Caution: If the device mode is "manual", Scheduling won't work. Please make sure the device mode is "auto".

press the button "switch mode" for "auto" mode.

