Here is a python3 based script to graph trunk player stats:

A guide to install can be inferred from my Trunk Player stats plugin page [link](https://github.com/robotastic/trunk-recorder/wiki/Monitoring-system-performance,-activity-&-email-alerts#munin-trunk-recorder-call-activity-plugin)

```
#!/usr/bin/python3
import subprocess
import sys

title = "Trunk Player per 5min"
timeSpan = '5 minutes ago'

if('config' in sys.argv):
	print('graph_title '+title)
	print('graph_vlabel Count')
	print('graph_printf %.0lf' )	
	print('graph_category trunkplayer')
	print('value1.label Listeners')
	print('value2.label Valid')
	print('value3.label Failed Login')
	print('value4.label Duplicate Calls')
	print('value5.label Missing TG')
	sys.exit()

proc = subprocess.run(['journalctl', '--no-pager', '-u', 'rdio-scanner.service', '--since', timeSpan], capture_output=True, text=True)

invalidCode = duplicateCalls = missingTG = validTG = listeners = 0

### temp storage between runs, incase next run doesnt have listener count
f = open("/tmp/muninTrunkPlayer.txt", "a+")
f.seek(0)
listeners = f.read()
if not listeners:
	listeners = 0
###

for line in proc.stdout.splitlines():
	if 'listeners count is' in line:#how often listed ?
		listeners = line.split()[-1]
	if 'invalid access code' in line:
		invalidCode+=1
	if 'duplicate call rejected' in line:
		duplicateCalls+=1
	if 'no matching system' in line:
		missingTG+=1
	if 'success' in line:
		validTG+=1
		
		
print("value1.value "+str(listeners))
print("value2.value "+str(validTG))
print("value3.value "+str(invalidCode))
print("value4.value "+str(duplicateCalls))
print("value5.value "+str(missingTG))


### update temp storage
f.seek(0)
f.truncate()
f.write(str(listeners))
f.close()
###
```