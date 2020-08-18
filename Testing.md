
Debugging Integration Tests
---------------------------

Note: this is quite old now and I haven't had a chance to test if it still works yet. 

### With Android Studio 

[Hot Reload For Flutter Integration Tests](https://medium.com/flutter-community/hot-reload-for-flutter-integration-tests-e0478b63bd54) 

-   Needed to add --disable-service-auth-codes 

-   Port may need to be 8888 - I had tried using 8889 and was having problems, could have been coincidence that changing to 8888 fixed the problem

My setup that worked: 

![](https://lh6.googleusercontent.com/npofw7k2ESSKr5Jzy_EzQuIgNjaeS1g8xtfqSxh3IYpd0ylUTjDo2S4N_aeMurrvmR5rIRUnamj7LxvMi6__tFqF1vuZgmhY6ClD0tL4KEg_klikvbNNFKqIfGztvbGVXHtUaW64)

![](https://lh3.googleusercontent.com/WE_x62GEhO2g1msIszKwjpXc9riOv_Z77sDdpNxWyaF1qxsHoKKxZYv8OwSh4w3Pf1si4ezBn_Cp8n5dd8gGnuhx_YkG0NRJ0FScjCpTzW_5t36rVbV8dTB5wvkFUy7RtLX67c_p)

### with VSCode 

See also Toolchain > IDEs > [VSCode](https://docs.google.com/document/d/1rtFzX4uFHd1ZrPO08KHpcaneo5l-064JP07cEQh0NWk/edit#heading=h.8qqqnmax2b6s)

Added a macro using [this](https://marketplace.visualstudio.com/items?itemName=geddski.macros) extension that restarts the app and opens the debug options

```yaml
"macros": {
       "restartIntegrationTest": [
           "flutter.hotRestart",
           "workbench.action.debug.selectandstart",
       ]
   }
```

And a keyboard shortcut that uses the macro 

```yaml
{
  "key": "cmd+d",
  "command": "macros.restartIntegrationTest"
}
```

This allows me to wait till the restart finishes then hit enter to launch my Driver config - around 2-3 seconds wait vs. 15-20 for flutter driver from command line and more importantly, allows debugging

### Limitations 

Flutter Driver currently has no way to interact with UI from plugins (eg. signing in etc.) 

- Apparently can access adb from test script 
- <https://github.com/flutter/flutter/issues/12561>

[Testing gestures using Flutter driver](https://medium.com/flutter-community/testing-gestures-using-flutter-driver-b37981c24366)