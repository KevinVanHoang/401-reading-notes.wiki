Readings: Log Clearing

[Log Tampering 101](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)


## Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article.
* Avoiding Detection: Hackers clear log files to avoid leaving evidence of their unauthorized access or malicious activities. By erasing logs, they reduce the chances of being detected by system administrators or security analysts.

* Hiding Their Tracks: Log files contain information about the hacker's actions, including the commands they executed and the systems they accessed. By clearing logs, hackers can cover their tracks and make it more difficult for investigators to trace their activities back to them.

* Evading Accountability: Clearing log files helps hackers avoid accountability for their actions. Without evidence in the logs, it becomes harder for authorities to attribute the breach or cyberattack to a specific individual or group.

## What are three methods by which you can clear logs in a Windows system?
* Using clearlogs.exe: This executable file can clear security logs on a Windows system. The command "clearlogs.exe -sec" is used to clear security logs specifically.

* Leveraging Meterpreter: Meterpreter, a payload created by Metasploit, can be used to clear all logs in a Windows system. The command "clearev" in Meterpreter clears security, application, and system logs.

* Windows Event Viewer: Even if auditing is disabled, logs can be cleared using the Windows Event Viewer. Users can navigate to the Event Viewer, right-click on the type of logs they want to clear, and select "Clear All Events."
## What are the four steps in the process of covering your tracks.
* Disable auditing: Turn off logging to prevent the recording of hacker activities.

* Clear logs: Erase existing log entries to remove evidence of unauthorized access or malicious actions.

* Modify logs: Alter log entries to falsify information or mislead investigators about the hacker's activities.

* Delete commands: Clear the command history to prevent administrators from seeing the commands executed by the hacker, further obscuring their actions and identity.