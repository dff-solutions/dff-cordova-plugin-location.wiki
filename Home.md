Welcome to the dff-cordova-plugin-location wiki!

# System design

## Permissions
- [ACCESS_COARSE_LOCATION]
- [ACCESS_FINE_LOCATION]
- [FOREGROUND_SERVICE]
- [WAKE_LOCK] to [Keep the device awake]

## Features
- [FEATURE_LOCATION_GPS]
- [FEATURE_LOCATION_NETWORK]

## Service

Foreground service with notification ([Running a service in the foreground])


## Database 
- [realm] database
  - locations
  - criteria
    - location updates
    - proximity

All need uniqe ids.

## [LocationManager]
- publish functionality though plugin actions
- store citeria and proximity alerts

- on
    - plugin initialize, [ACTION_BOOT_COMPLETED], [ACTION_MY_PACKAGE_REPLACED]
        - load criteria and proximity alerts and listen
        - listen 
            - [ ] using foreground service or
            - [ ] PendingIntent?
    - location update
        ...

# Quellen

- [Background Execution Limits]
- [Background Location Limits]
- [LocationManager]
  - [requestLocationUpdates]
  - [Criteria]

[Background Execution Limits]: https://developer.android.com/about/versions/oreo/background
[Background Location Limits]: https://developer.android.com/about/versions/oreo/background-location-limits
[Running a service in the foreground]: https://developer.android.com/guide/components/services.html#Foreground
[Keep the device awake]: https://developer.android.com/training/scheduling/wakelock
[Criteria]: https://developer.android.com/reference/android/location/Criteria.html
[LocationManager]: https://developer.android.com/reference/android/location/LocationManager.html
[requestLocationUpdates]: https://developer.android.com/reference/android/location/LocationManager.html#requestLocationUpdates(long,%2520float,%2520android.location.Criteria,%2520android.app.PendingIntent)
[ACCESS_COARSE_LOCATION]: https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_COARSE_LOCATION
[ACCESS_FINE_LOCATION]: https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_FINE_LOCATION
[FOREGROUND_SERVICE]: https://developer.android.com/reference/android/Manifest.permission.html#FOREGROUND_SERVICE
[WAKE_LOCK]: https://developer.android.com/reference/android/Manifest.permission.html#WAKE_LOCK
[ACTION_BOOT_COMPLETED]: https://developer.android.com/reference/android/content/Intent#ACTION_BOOT_COMPLETED
[ACTION_MY_PACKAGE_REPLACED]: https://developer.android.com/reference/android/content/Intent.html#ACTION_MY_PACKAGE_REPLACED
[FEATURE_LOCATION_GPS]: https://developer.android.com/reference/android/content/pm/PackageManager.html#FEATURE_LOCATION_GPS
[FEATURE_LOCATION_NETWORK]: https://developer.android.com/reference/android/content/pm/PackageManager.html#FEATURE_LOCATION_NETWORK
[realm]: https://realm.io/