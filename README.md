# OMODA EV Launcher V1 prototype
Android 14 / landscape / responsive 24:9 layout. Native Java, no external dependencies.
Upload all files including .github to a GitHub repository, enable Actions, run Build APK, download OMODA-EV-APK artifact and extract app-debug.apk. Debug signing only.
BLE: select adapter manually; assumes FFF0 service, FFF1 notify, FFF2 write. Firmware variants may differ. Read-only ELM initialization and 010D speed / ATRV adapter supply voltage. ATRV is NOT traction battery voltage. Proprietary OMODA EV PIDs are not supplied; SOC, range, temperature, trip and weather are placeholders. Car is a stylized vector, not a 3D model. Music and navigation launch external apps. No tested APK or vehicle verification. AI Box firmware may restrict HOME selection or BLE access. Test parked. Do not rely on app for driving or safety information.

V2: 24:9 reference-inspired layout, procedural night landscape and stylized vector vehicle. Weather and EV-specific PIDs remain unavailable; music opens an external player. APK not built or hardware tested.
