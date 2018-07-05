**Only for hilink mode modem!** <br />
Works well in Chrome. A little slow in Firefox.

1. Copy <br />
`disco/uavpal/bin/uavpal_disco.sh` <br />
`disco/uavpal/bin/uavpal_web.sh` <br />
`disco/uavpal/bin/websocketd` <br />
to your Disco (`/data/ftp/uavpal/bin`).
2. Mark them as executables `chmod a+x`
3. Reboot Disco.
4. Connect your computer/device to the Disco's wifi or the Disco's Zerotier network.
5. Open with a browser: `map/setup.html`
6. Fill in and save values.
7. Click "Ready to Map!"
8. Click "Start" at lower left. If using Zerotier, add `?discozip=[disco's zerotier ip]` to `index.html` <br />
(eg `file:///..../disco4g/map/index.html?discozip=12.34.56.78`)

* `trackCellTower=false` http param to turn off cell tower tracking. For those without access to good cell tower location data.
* The web app cache cell towers location to localStorage. Clear localStorage if you want to recache tower locations. Beware, tokens and mobile provider information are also stored in localStorage.

Sample video of a replay: https://youtu.be/-GPQndKWVr8