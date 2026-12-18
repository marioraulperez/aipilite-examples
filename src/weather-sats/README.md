CIRA SLIDER tiles on the 128×128 panel. One PNG at a time, scaled with PNGdec, then discarded.

```sh
# build & upload
pio run -e weather-sats -t upload
```

Hold **B** (GPIO42) at boot for the Wi-Fi AP `Sat-Config` (http://192.168.4.1). Short **B** next satellite, short **A** previous. Hold **A** for 3 seconds to power off. The dim status LED is violet for dark/night images, green when terrain is detected, and blue otherwise. Refresh every 10 minutes.
