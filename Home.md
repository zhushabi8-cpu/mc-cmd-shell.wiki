Welcome to the mc-cmd-shell wiki!
MCCmdShellMod Wiki
A Fabric mod that lets you execute Windows CMD commands in Minecraft.
Commands
All commands require correct spacing.
1. Start CMD Process
plaintext
/cmd start
Starts an independent CMD process
Space between cmd and start is required
Process will stay open
2. Run Normal Commands
plaintext
/cmd run <command>
Executes a normal system command
Space after run is required
Example:
plaintext
/cmd run dir
/cmd run echo hello
3. Confirm Dangerous Commands
plaintext
/cmd confirm
Only used for second confirmation
No command after confirm
Use when the mod warns you about dangerous actions
4. Stop CMD Process
plaintext
/cmd stop
Stops the running CMD process
Use if the process freezes or is no longer needed
Notes
Always use correct spacing
Normal commands: /cmd run
Dangerous actions: use /cmd confirm to approve
Close process: /cmd stop