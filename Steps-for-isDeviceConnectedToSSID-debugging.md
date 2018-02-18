1. Download the v2.1.0-BETA1 aar from here: https://github.com/isuPatches/WiseFy/releases/tag/v2.1.0-BETA1
2. Import aar into project

![New Module](https://github.com/isuPatches/WiseFy/blob/2.x/documentation/new-module.png)

![Import AAR](https://github.com/isuPatches/WiseFy/blob/2.x/documentation/import-aar.png)

![WiseFy Release](https://github.com/isuPatches/WiseFy/blob/2.x/documentation/wisefy-release.aar.png)

3. Adjust your gradle (comment out WiseFy from Jcenter / Maven Central and import local aar)

```groovy
// WiseFy
// implementation 'com.isupatches:wisefy:2.0.1' // Commented out for test
implementation project(":wisefy-release") // For test
```

4. Use this code in the `onCreate` of a test activity (replacing the "CantTouchThis5g" with your network)

```java
WiseFy wisefy = new WiseFy.brains(this).logging(true).getSmarts();

// Ensure WiFi is enabled
if (!wisefy.isWifiEnabled()) {
    wisefy.enableWifi();
}

// Check if we're connected to the desired network
if (wisefy.isDeviceConnectedToSSID("CantTouchThis5g")){
    return; // Early return
}

// The following line will disconnect from any current network and switch to the desired network
wisefy.connectToNetwork("CantTouchThis5g", 3000);
```

5. Filter the logs on WiseFy

![Logcat](https://github.com/isuPatches/WiseFy/blob/2.x/documentation/logcat.png)

https://github.com/isuPatches/WiseFy/blob/2.x/documentation/logcat.png

```
02-17 21:07:46.160 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: Current SSID: CantTouchThis, Desired SSID: CantTouchThis5g
02-17 21:07:46.202 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: Waiting 3000 milliseconds to connect to network with ssid CantTouchThis5g
02-17 21:07:46.204 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: Current SSID: <unknown ssid>, Desired SSID: CantTouchThis5g
02-17 21:07:47.205 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: Current time: 1518923267204, End time: 1518923269202 (waitToConnectToSSID)
02-17 21:07:47.210 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: Current SSID: CantTouchThis5g, Desired SSID: CantTouchThis5g
02-17 21:07:47.215 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: networkInfo: [type: WIFI[], state: CONNECTED/CONNECTED, reason: (unspecified), extra: "CantTouchThis5g", failover: false, available: true, roaming: false]
02-17 21:07:47.216 5590-5590/com.isupatches.wisefysample D/WiseFyConnection: Network is connected
```

Please note `available: true` and `state: CONNECTED/CONNECTED`.  

I am looking to verify three things:

1. We correctly see a network with a matching SSID
2. That the network we're trying to connect to is available 
3. That the network we're trying to connect to is connected

After the logs are collected, we can see what is going on :)