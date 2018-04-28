Currently support to fetch 3 types of data, which are:
* listed symbol information
* day level OHCL data
* tick data

Their corresponding control commands are:
```
FETCH SYMBOL
FETCH OHCL {start_date} {end_date}
FETCH TICK {date}
```
where parameters enclosed by {} are mandatory parameters you have to specified, where date is always in format of 'YYYY-MM-DD' or other pre-defined keywords like TODAY, LASTCLOSEDTRADEDAY, t, T, T+5, t-10.

The only thing you need to do is write commands you needed into a control batch file then put it to ./ctrls folder, be sure to update symbol info before update OHCL or tick data. An existing example is ./ctrls/everyday_update.ctrl with content of:
```
FETCH SYMBOL
FETCH OHCL 2017-01-01 LASTCLOSEDTRADEDAY
FETCH TICK LASTCLOSEDTRADEDAY
```
When you're done, use below command to execute the batch file:
```
cd stock
python3 -m cmd_core.ctrl_script_hdl ctrls/everyday_update.ctrl
```

The batch file would take sometime to run. To see detailed log, you can open another terminal, then execute:
```
mosquitto_sub -t "#"
```
which open a MQTT instance subscribing all messages. Also you can choose any other MQTT client you like.

Downloaded data would be stored at:
* $data_root/symbol_list
* $data_root/day_quotes
* $data_root/tick_quotes
