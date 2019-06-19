<!-- TOC -->

- [System design](#system-design)
    - [Permissions](#permissions)
    - [Features](#features)
    - [Service](#service)
    - [Database](#database)
    - [LocationManager](#locationmanager)
- [Configuration](#configuration)
    - [LocationConfig](#locationconfig)
    - [LocationUpdateRequest](#locationupdaterequest)
    - [LocationCriteria](#locationcriteria)
    - [Accuracy requirement](#accuracy-requirement)
    - [Power requirement](#power-requirement)
    - [LocationProvider](#locationprovider)
    - [ProximityAlert](#proximityalert)
    - [LocationDbConfig](#locationdbconfig)
- [Quellen](#quellen)

<!-- /TOC -->

# System design

## Permissions
- [ACCESS_COARSE_LOCATION]
- [ACCESS_FINE_LOCATION]
- [FOREGROUND_SERVICE]
- [WAKE_LOCK] to [Keep the device awake]

## Features
- [FEATURE_LOCATION]
- [FEATURE_LOCATION_GPS]
- [FEATURE_LOCATION_NETWORK]

## Service

Foreground service with notification ([Running a service in the foreground]).
Must not handle location specific functionality.
It should just exist and show notification.
That marks the app as `in foreground`.

## Database 
- [realm] database
  - locations
  - criteria
    - location updates
    - proximity

All need uniqe ids.

## LocationManager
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

# Configuration

## LocationConfig

```ts
interface LocationConfig {
    locationUpdateRequests: LocationUpdateRequest[];
    proximityAlerts: ProximityAlert[];
    db: LocationDbConfig;
    foreground: boolean;
}
```

## LocationUpdateRequest

An update request for locations. Either `provider` or `criteria`
must not be null. If both are set `provider` wins.
Please see [requestLocationUpdates] for details.

```ts
interface LocationUpdateRequest {
    /**
     * Unique id to update/delete request.
     */
    id: string;

    /**
     * Optional criteria for location updates.
     */
    citeria?: LocationCriteria;

    /**
     * Minimum time interval between location updates, in milliseconds.
     */
    minTime: number;

    /**
     * Minimum distance between location updates, in meters.
     */
    minDistance: number;

    /**
     * The name of the provider with which to register.
     */
    provider?: LocationProvider;

    /**
     * If only a single update is requested.
     * Defaults to false.
     */
    single: boolean;
}
```

## LocationCriteria

Indicates criteria for selecting a location provider.
Please see [Criteria] for a detailed description.

```ts
interface LocationCriteria {
    /**
     * Indicates the desired accuracy for latitude and longitude.
     * Accuracy may be ACCURACY_FINE if desired location is fine,
     * else it can be ACCURACY_COARSE.
     * More accurate location may consume more power and may take longer.
     */
    accuracy: number;

    /**
     * Indicates whether the provider must provide altitude information.
     * Not all fixes are guaranteed to contain such information.
     */
    altitudeRequired: boolean;

    /**
     * Indicates the desired bearing accuracy.
     * Accuracy may be ACCURACY_LOW, ACCURACY_HIGH, or NO_REQUIREMENT.
     * More accurate location may consume more power and may take longer.
     */
    bearingAccuracy: number;

    /**
     * Indicates whether the provider must provide bearing information.
     * Not all fixes are guaranteed to contain such information.
     */
    bearingRequired: boolean;

    /**
     * Indicates whether the provider is allowed to incur monetary cost.
     */
    costAllowed: boolean;

    /**
     * Indicates the desired horizontal accuracy (latitude and longitude).
     * Accuracy may be ACCURACY_LOW, ACCURACY_MEDIUM, ACCURACY_HIGH
     * or NO_REQUIREMENT.
     * More accurate location may consume more power and may take longer.
     */
    horizontalAccuracy: number;

    /**
     * Indicates the desired maximum power level.
     * The level parameter must be one of NO_REQUIREMENT,
     * POWER_LOW, POWER_MEDIUM, or POWER_HIGH.
     */
    powerRequirement: number;

    /**
     * Indicates the desired speed accuracy.
     * Accuracy may be ACCURACY_LOW, ACCURACY_HIGH, or NO_REQUIREMENT.
     * More accurate location may consume more power and may take longer.
     */
    speedAccuracy: number;

    /**
     * Indicates whether the provider must provide speed information.
     */
    speedRequired: boolean;

    /**
     * Indicates the desired vertical accuracy (altitude).
     * Accuracy may be ACCURACY_LOW, ACCURACY_MEDIUM, ACCURACY_HIGH or
     * NO_REQUIREMENT.
     * More accurate location may consume more power and may take longer.
     */
    verticalAccuracy: number;
}
```

## Accuracy requirement

All details are taken from [Criteria].

```ts
/**
 * A constant indicating an approximate accuracy requirement.
 */
const ACCURACY_COARSE: number = 2; // (0x00000002)

/**
 * A constant indicating a finer location accuracy requirement.
 */
const ACCURACY_FINE: number = 1; // (0x00000001)

/**
 * A constant indicating that the application does not choose
 * to place requirement on a particular feature.
 */
const NO_REQUIREMENT: number = 0; // (0x00000000) 

/**
 * A constant indicating a low location accuracy requirement -
 * may be used for horizontal, altitude, speed or bearing accuracy.
 * For horizontal and vertical position this corresponds
 * roughly to an accuracy of greater than 500 meters.
 */
const ACCURACY_LOW: number =  1; // (0x00000001)

/**
 * A constant indicating a medium accuracy requirement -
 * currently used only for horizontal accuracy.
 * For horizontal position this corresponds roughly to to an accuracy of
 * between 100 and 500 meters.
 */
const ACCURACY_MEDIUM: number = 2; // (0x00000002)

/**
 * A constant indicating a high accuracy requirement -
 * may be used for horizontal, altitude, speed or bearing accuracy.
 * For horizontal and vertical position this corresponds roughly to an
 * accuracy of less than 100 meters.
 */
const ACCURACY_HIGH: number = 3; // (0x00000003)
```

## Power requirement

All details are taken from [Criteria].

```ts
/**
 * A constant indicating a low power requirement.
 */
const POWER_LOW: number = 1; // (0x00000001) 

/**
 * A constant indicating a medium power requirement. 
 */
const POWER_MEDIUM: number =  2; // (0x00000002) 

/**
 * A constant indicating a high power requirement.
 */
const POWER_HIGH: number = 3; // (0x00000003) 
```

## LocationProvider

```ts
type LocationProvider = "gps" | "network" | "passive"
```

## ProximityAlert

All details are taken from [addProximityAlert];

```ts
interface ProximityAlert {
    /**
     * Unique id to update/delete alert.
     */
    id: string;

    /**
     * The latitude of the central point of the alert region.
     */
    latitude: number;

    /**
     * The longitude of the central point of the alert region.
     */
    longitude: number;

    /**
     * The radius of the central point of the alert region, in meters
     */
    radius: number;

    /**
     * Time for this proximity alert, in milliseconds, or -1 to indicate no expiration
     */
    expiration: number
}
```

## LocationDbConfig

```ts
interface LocationDbConfig {
    /**
     * Directory for database
     */
    directory?: string;

    /**
     * Encryption key for database
     */
    key?: number[];
    
    /**
     * Name of database file
     */
    name?: string;
}
```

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
[addProximityAlert]: https://developer.android.com/reference/android/location/LocationManager.html#addProximityAlert(double,%2520double,%2520float,%2520long,%2520android.app.PendingIntent)
[ACCESS_COARSE_LOCATION]: https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_COARSE_LOCATION
[ACCESS_FINE_LOCATION]: https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_FINE_LOCATION
[FOREGROUND_SERVICE]: https://developer.android.com/reference/android/Manifest.permission.html#FOREGROUND_SERVICE
[WAKE_LOCK]: https://developer.android.com/reference/android/Manifest.permission.html#WAKE_LOCK
[ACTION_BOOT_COMPLETED]: https://developer.android.com/reference/android/content/Intent#ACTION_BOOT_COMPLETED
[ACTION_MY_PACKAGE_REPLACED]: https://developer.android.com/reference/android/content/Intent.html#ACTION_MY_PACKAGE_REPLACED
[FEATURE_LOCATION_GPS]: https://developer.android.com/reference/android/content/pm/PackageManager.html#FEATURE_LOCATION_GPS
[FEATURE_LOCATION_NETWORK]: https://developer.android.com/reference/android/content/pm/PackageManager.html#FEATURE_LOCATION_NETWORK
[FEATURE_LOCATION]: https://developer.android.com/reference/android/content/pm/PackageManager.html#FEATURE_LOCATION
[realm]: https://realm.io/