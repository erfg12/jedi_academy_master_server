## Getting Started

1. Download DPMaster 3.3 - https://icculus.org/twilight/darkplaces/files/?C=M;O=D
2. Modify your game's multiplayer configuration file to point sv_master1 to your masterserver
3. Modify any game server configuration sv_master1 to point to your masterserver
4. Run start.bat

## Notes

When hosting a server to talk to the masterserver on the same PC, don't use set 127.0.0.1, use the local ipconfig, otherwhise you'll get a warning and it won't work.

seta sv_master1 "192.168.0.10" // <-- example