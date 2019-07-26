<!-- TOC -->

- [Requirements](#requirements)
- [Use cases](#use-cases)
    - [Interfaces](#interfaces)
        - [LocationPlugin](#locationplugin)
        - [LocationFilter](#locationfilter)
        - [LocationUpdateEvent](#locationupdateevent)
        - [LocationStatusChangedEvent](#locationstatuschangedevent)
        - [ProviderStatus](#providerstatus)
        - [ProviderEnabledEvent](#providerenabledevent)
        - [ProximityAlertEvent](#proximityalertevent)
        - [ProximityAlertEventFilter](#proximityalerteventfilter)
    - [Actions](#actions)
        - [setConfig](#setconfig)
        - [getConfig](#getconfig)
        - [requestLocationUpdate](#requestlocationupdate)
        - [deleteLocationUpdateRequets](#deletelocationupdaterequets)
        - [getLocationUpdateRequests](#getlocationupdaterequests)
        - [requestProximityAlert](#requestproximityalert)
        - [deleteProximityAlert](#deleteproximityalert)
        - [getProximityAlerts](#getproximityalerts)
        - [pause](#pause)
        - [resume](#resume)
        - [getLocations](#getlocations)
        - [deleteLocations](#deletelocations)
        - [getProximityAlertEvents](#getproximityalertevents)
        - [deleteProximityAlertEvents](#deleteproximityalertevents)
        - [startForeground](#startforeground)
        - [stopForeground](#stopforeground)
        - [getLastKnownLocation](#getlastknownlocation)
        - [isLocationEnabled](#islocationenabled)
        - [getAllProvider](#getallprovider)
        - [getProvider](#getprovider)
        - [isProviderEnabled](#isproviderenabled)
        - [readDiagnostics](#readdiagnostics)
        - [onLocationStatusChanged](#onlocationstatuschanged)
        - [onLocationUpdate](#onlocationupdate)
        - [onProviderEnabled](#onproviderenabled)
        - [onProximityAlert](#onproximityalert)
- [System design](#system-design)
    - [Permissions](#permissions)
    - [Features](#features)
    - [Service](#service)
    - [Database](#database)
    - [LocationManager](#locationmanager)
    - [Location filter](#location-filter)
    - [PendingIntents](#pendingintents)
- [Configuration](#configuration)
    - [LocationConfig](#locationconfig)
        - [LocationDbConfig](#locationdbconfig)
    - [LocationUpdateRequest](#locationupdaterequest)
    - [LocationCriteria](#locationcriteria)
        - [Accuracy requirement](#accuracy-requirement)
        - [Power requirement](#power-requirement)
    - [LocationProvider](#locationprovider)
    - [ProximityAlert](#proximityalert)
- [Diagnostics](#diagnostics)
- [Quellen](#quellen)

<!-- /TOC -->

# Requirements

- Android `<= 8`
- Get location updates from device
    - Define update criteria
- Get alerts for geofences (proximity)
    - Store events in background to allow evaluation later

# Use cases

![Location use cases](out/assets/location-plugin-usecases/location-plugin-usecases.svg)

## Interfaces

### LocationPlugin

```ts
interface LocationPlugin {
    setConfig(config: LocationConfig): void;
    getConfig(): LocationConfig;

    /**
     * Request location update.
     *
     * @param {LocationUpdateRequest} request
     * @return request id.
     */
    requestLocationUpdate(request: LocationUpdateRequest): string;

    /**
     * Delete location update request.
     *
     * @param {string} id request id
     * @return deleted request or null if no request with this id exists.
     */
    deleteLocationUpdateRequest(id: string): LocationUpdateRequest | null;

    /**
     * Get all known location update requests.
     *
     * @return All requests.
     */
    getLocationUpdateRequests(): { [key: string]: LocationUpdateRequest };

    /**
     * Add proximity alert.
     *
     * @param {ProximityAlert} alert alert
     * @return alert id.
     */
    requestProximityAlert(alert: ProximityAlert): string;

    /**
     * Delete proximit alert.
     *
     * @param {string} id alert id
     * @return deleted request or null if no alert with this id exists.
     */
    deleteProximityAlert(id: string): ProximityAlert | null;

    /**
     * Get all proximity alerts.
     *
     * @return all known alerts
     */
    getProximityAlerts(): { [key: string]: ProximityAlert };

    /**
     * Delete proximity alert events filtert by parameters.
     *
     * @param {ProximityAlertEventFilter} filter for filtering proximity alert events
     * @return 1 if success, 0 otherwise
     */
    deleteProximityAlertEvents(filter: ProximityAlertEventFilter): number;

    /**
 * Returns an array of proximity alert events filtered by given parameters.
 * 
 * @param {ProximityAlertEventFilter} filter for filtering proximity alert events 
 * @return {ProximityAlertsEvents[]} array of proximity alert events
 */
    getProximityAlerts(filter: ProximityAlertEventFilter): ProximityAlertsEvents[];

    pause(): void;
    resume(): void;
    getLocations(filter: LocationFilter): Location[];
    deleteLocations(filter: LocationFilter): number;
    startForeground(): boolean;
    stopForeground(): boolean;
    getLastKnownLocation(provider: string): Location;
    isLocationEnabled(): boolean;
    getAllProvider(): string[];
    getProvider(name: string): LocationProvider
    isProviderEnabled(): boolean;
    readDiagnostics(): LocationDiagnostics;

    onLocationUpdate(): Observable<LocationUpdateEvent>;
    onProximityAlert(): Observable<ProximityAlertEvent>;
    onLocationStatusChanged(): Observable<LocationStatusChangedEvent>;
    onProviderEnabled(): Observable<ProviderEnabledEvent>
}
```

### LocationFilter

```ts
interface LocationFilter {

 /**
  * Array of ids of location.
  */  
  ids?: string[];

 /**
  * Maximum number of queried locations.
  */
  limit?: number;

 /**
  * Specific time of a location.
  */
  time?: number;

 /**
  * Time from where locations will be queried. 
  */
  timeFrom?: number;

 /**
  * Time until locations will be queried.
  */
  timeTo?: number;

 /**
  * Field which to sort by.
  */
  sortField?: string;

 /**
  * Ascending if true, descending otherwise.
  */
  sortOrder?: boolean;
}
```

### LocationUpdateEvent

```ts
interface LocationUpdateEvent {
    
  /**
   * Location update request id.
   */
   requestId: string;

  /**
   * Location provided.
   */
   location: Location;
}
```

### LocationStatusChangedEvent

```ts
interface LocationStatusChangedEvent {
  /**
   * Provider name. Is null till API level 29.
   */
   provider?: string;

  /**
   * Status of provider.
   */
   status: ProviderStatus;

  /**
   * Friendly name of status.
   */
   statusName: string;
}
```

### ProviderStatus

```ts
export enum ProviderStatus {
    OUT_OF_SERVICE = 0,
    TEMPORARILY_UNAVAILABLE = 1,
    AVAILABLE = 2,
}
```

### ProviderEnabledEvent

```ts
interface ProviderEnabledEvent {
  /**
   * Provider name. Is null till API level 29.
   */
   provider?: string;

  /**
   * If provider is disabled or enabled.
   */
   enabled: boolean;
}
```

### ProximityAlertEvent

```ts
interface ProximityAlertEvent {
  /**
   * Unique id of event.
   */
   id: string;

  /**
   * Id of related proximity alert.
   */
   alertId: string;

  /**
   * UTC time of this event, in milliseconds since January 1, 1970.
   */
   time: number;

  /**
   * If device is entering or exiting region.
   */
   entering: boolean;
}
```

### ProximityAlertEventFilter

```ts
interface ProximityAlertEventFilter {
  
 /**
  * Array of ids of proximity alert.
  */  
  ids?: string[];

 /**
  * Array of AlertIds of proximity alert.
  */  
  alertIds?: string[];

 /**
  * Maximum number of queried proximity alerts.
  */
  limit?: number;

 /**
  * Specific time of a proximity alert.
  */
  time?: number;

 /**
  * Time from where proximity alerts will be queried. 
  */
  timeFrom?: number;

 /**
  * Time until proximity alerts will be queried.
  */
  timeTo?: number;

 /**
  * Field which to sort by.
  */
  sortField?: string;

 /**
  * Ascending if true, descending otherwise.
  */
  sortOrder?: boolean;
}
```

## Actions

See [USAGE_LOCATION] for detailed description of the actions.

### setConfig

Set config for location component. Without configuration no locations
are requested.

### getConfig

Get current config.

### requestLocationUpdate

Request location updates for given criteria.

### deleteLocationUpdateRequets

Delete location update request.

### getLocationUpdateRequests

Get all known location update requests.

### requestProximityAlert

Request proximity alert.

### deleteProximityAlert

Delete proximit alert.

### getProximityAlerts

Get all known proximity alerts.

### pause

Pause location updates and proximity alerts.

### resume

Resume location updates and proximity alerts.

### getLocations

Get locations filtered by [LocationFilter].

### deleteLocations

Delete locations filtered by [LocationFilter].

### getProximityAlertEvents

Get proximity alert events fitlered by [ProximityAlertEventFilter].

### deleteProximityAlertEvents

Delete proximity alert events filterd by [ProximityAlertEventFilter].

### startForeground

Start foreground service with notifcation to keep on receiving
location updates.

### stopForeground

Stop foreground service.

### getLastKnownLocation

Returns a Location indicating the data from the last known location
fix obtained from the given provider. 

### isLocationEnabled

Get current enabled/disabled state of location.

### getAllProvider

Get all known providers.

### getProvider

Returns a provider based on given provider name.

### isProviderEnabled

Checks is given provider is enabled.

### readDiagnostics

Read diagnostics.

### onLocationStatusChanged

Listen to location mode changes.

### onLocationUpdate

Listen to location updates.

### onProviderEnabled

Listen to location providers.

### onProximityAlert

Listen to proximity alerts.

# System design

## Permissions
- [ACCESS_COARSE_LOCATION]
- [ACCESS_FINE_LOCATION]
- [FOREGROUND_SERVICE]
- [WAKE_LOCK] to [Keep the device awake]?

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
- store criteria and proximity alerts
- on
    - plugin initialize, [ACTION_BOOT_COMPLETED], [ACTION_MY_PACKAGE_REPLACED]
        - load criteria and proximity alerts and listen
        - listen 
            - [ ] using listener or
            - [x] PendingIntent?
    - location update ...

## Location filter

[LocationCriteria](#locationcriteria) do not allow to specify exact
accurancy in meters ([Accuracy requirement](#accuracy-requirement)).
There might be a requirements to filter location updates more specific.

## PendingIntents

During runtime a [PendingIntent] for each [LocationUpdateRequest](#locationupdaterequest)and [ProximityAlert](#proximityalert) has to be created.
To interact with the [LocationManager] those [PendingIntent] have to be kept
in a Map and referenced by their id.

```java
Map<String, PendingIntent> pendingIntents;
```

[PendingIntent]s from location updates and proximity alerts should be
received by [BroadcastReceiver][broadcasts].
A [JobService] might be required to get enough time
to handle location updates in [broadcasts].

# Configuration

- Requests for location updates
- Requests for proximity alerts
- Database settings like db name, directory and encryption key.
- If app should stay in foreground to insist on location updates ([Background Location Limits]).
- If location requests and proximity alert are paused.

## LocationConfig

```ts
interface LocationConfig {
  /**
   * Location update requests.
   */
  locationUpdateRequests?: { [key: string]: LocationUpdateRequest };

  /**
   * Proximity alerts.
   */
  proximityAlerts?: { [key: string]: ProximityAlert };

  /**
   * Database configuration.
   */
  db?: LocationDbConfig;

  /**
   * If app should stay in foreground to actively receive
   * location updates when not in foreground.
   */
  foreground?: boolean;

  /**
   * If location updates and proximity updates should be paused.
   */
  paused?: boolean;
}
```

### LocationDbConfig

```ts
interface LocationDbConfig {
  /**
   * Directory for database.
   */
  directory?: string;

  /**
   * Encryption key for database.
   */
  key?: number[];

  /**
   * Name of database file.
   */
  name?: string;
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
  criteria?: LocationCriteria;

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
   * Default is false.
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
    isAltitudeRequired: boolean;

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
    isBearingRequired: boolean;

    /**
     * Indicates whether the provider is allowed to incur monetary cost.
     */
    isCostAllowed: boolean;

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
    isSpeedRequired: boolean;

    /**
     * Indicates the desired vertical accuracy (altitude).
     * Accuracy may be ACCURACY_LOW, ACCURACY_MEDIUM, ACCURACY_HIGH or
     * NO_REQUIREMENT.
     * More accurate location may consume more power and may take longer.
     */
    verticalAccuracy: number;
}
```

### Accuracy requirement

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

### Power requirement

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

Please see [LocationProvider] for more details.

```ts
type LocationProvider = "gps" | "network" | "passive"
```

## ProximityAlert

All details are taken from [addProximityAlert].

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
     * The radius of the central point of the alert region, in meters.
     */
    radius: number;

    /**
     * Time for this proximity alert, in milliseconds, or -1 to indicate no expiration.
     */
    expiration: number;
}
```

# Diagnostics

Diagnostics give some details about the location functionality.
Especially interesting when most parts run in background.

```ts
interface LocationDiagnostics {
    /**
     * Time of last location update in milliseconds.
     */
    lastLocationUpdate?: number;

    /**
     * Time of last proximity in milliseconds.
     */
    lastProximityAlert?: number;
}
```

# Quellen

- [Background Execution Limits]
- [Background Location Limits]
- [Broadcasts]
- [PendingIntent]
    - [PendingIntent.equals]
- [JobService]
- [LocationManager]
    - [requestLocationUpdates]
    - [addProximityAlert]
    - [Criteria]

[Background Execution Limits]: https://developer.android.com/about/versions/oreo/background
[Background Location Limits]: https://developer.android.com/about/versions/oreo/background-location-limits
[Running a service in the foreground]: https://developer.android.com/guide/components/services.html#Foreground
[Keep the device awake]: https://developer.android.com/training/scheduling/wakelock
[broadcasts]: https://developer.android.com/guide/components/broadcasts.html
[JobService]: https://developer.android.com/reference/android/app/job/JobService.html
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
[PendingIntent]: https://developer.android.com/reference/android/app/PendingIntent.html
[PendingIntent.equals]: https://developer.android.com/reference/android/app/PendingIntent.html#equals(java.lang.Object)
[USAGE_LOCATION]: https://github.com/dff-solutions/dff.CordovaPlugin.Shuttleworker2/blob/dev-location/docs/USAGE_LOCATION.md
[LocationFilter]: #locationfilter
[ProximityAlertEventFilter]: #proximityalerteventfilter
[LocationProvider]: https://developer.android.com/reference/android/location/LocationProvider