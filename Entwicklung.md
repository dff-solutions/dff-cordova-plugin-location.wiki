<!-- TOC -->

- [TODO](#todo)
    - [[LocationPlugin]](#locationplugin)
        - [Models](#models)
        - [Dagger](#dagger)
        - [[realm]](#realm)
        - [Location und Proximity Alerts (Geofences)](#location-und-proximity-alerts-geofences)
        - [Actions](#actions)
    - [[PingPlugin]](#pingplugin)
    - [[ShuttlePingLocation]](#shuttlepinglocation)
        - [Module in Repositories verschieben ([ShuttlePingLocation])](#module-in-repositories-verschieben-shuttlepinglocation)
        - [Dokumentation](#dokumentation)

<!-- /TOC -->

# TODO

## [LocationPlugin]

### Models
    
- [x] Konfiguration
- [x] Datenbankkonfiguration
- [x] `LocationUpdateRequest`
- [x] `ProximityAlert`
- [x] Diagnoseinformation

### Dagger
    
- [x] `LocationCore`
- [x] `LocationPlugin`

### [realm]
- [x] Models
    - [x] GeoLocation
    - [x] ProximityAlertEvent
- [x] Helfer für die Kapselung des Zugriffs (CRUD)

### Location und Proximity Alerts (Geofences)

- [x] IntentFactory
- [ ] `LocationUpdateManager``
    - [x] Positions updates erfragen
    - [ ] Updates für Positionen entfernen
            ggf. Diff speichern und berechnen
    - [ ] **Trigger bem aktualisieren der Konfiguration** :exclamation:
        - **Roter Kasten** `LocationConfigUpdateManager`
    - [ ] Unit- und Instrumentation-Tests
- [ ] `BroadcastReceiver`
    - [ ] Events werfen
        - Positions Update
        - Geofence
        - Location Provider enabled
            - KEY_PROVIDER_ENABLED
        - Location Provider status update
            - KEY_STATUS_CHANGED
        - ggf.
            - [LocationListener.onProviderEnabled]
            - [LocationListener.onProviderDisabled]
            - [LocationListener.onStatusChanged]
        - [ ] Event an `JavaScript` senden
                (`CallbackHandler`, `CallbackHandlerHelper`)
    - [ ] Prüfen ob Logik in einen `Job` ausgelagert werden muss
        - [JobScheduler]
        - [WorkManager]
    - [ ] Unit- und Instrumentation-Tests

### Actions

- [ ] setConfig
- [ ] getConfig
- [ ] requestLocationUpdate
- [ ] deleteLocationUpdateRequets
- [ ] getLocationUpdateRequests
- [ ] requestProximityAlert
- [ ] deleteProximityAlert
- [ ] getProximityAlerts
- [ ] pause
- [ ] resume
- [ ] getLocations
- [ ] deleteLocations
- [ ] startForeground
- [ ] stopForeground
- [x] getLastKnownLocation
- [x] isLocationEnabled
- [x] getProviders
- [x] isProviderEnabled
- [x] readDiagnostics


## [PingPlugin]

- [x] Dagger Komponente `PingCore`
    - [ ] provide `LocationCoreComponent` und dazugehörige Klassen
- [ ] Abruf von Positionen ([LocationPlugin]) und setzen im [Ping] entsprechend
    der [PingPlugin-Konfiguration]

## [ShuttlePingLocation]

### Module in Repositories verschieben ([ShuttlePingLocation])

- Shared
    - `shared` :fast_forward: `dff-cordova-plugin-shared`
- [ ] Shuttle
    - `shuttle-core` :fast_forward: `dff-cordova-plugin-shuttle-core`x
- [ ] Ping
    - `ping-core` :fast_forward: `dff-cordova-plugin-ping-core`
    - `ping-plugin` :fast_forward: `dff-cordova-plugin-ping`
    - `shared` :fast_forward: `dff-cordova-plugin-shared`
- [ ] Location
    - `location-core` :fast_forward: `dff-cordova-plugin-location-core`
    - `location-plugin` :fast_forward: `dff-cordova-plugin-location`

### Dokumentation

- [ ] Wikis
- [ ] `Usage.md`

[ShuttlePingLocation]: https://github.com/dff-solutions/dff-cordova-plugin-ping/wiki/ShuttlePingLocation
[LocationPlugin]: https://github.com/dff-solutions/dff-cordova-plugin-location
[PingPlugin]: https://github.com/dff-solutions/dff-cordova-plugin-ping
[PingPlugin-Konfiguration]: https://github.com/dff-solutions/dff-cordova-plugin-ping/wiki/PingPlugin#konfiguration
[Ping]: https://github.com/dff-solutions/dff-cordova-plugin-ping/wiki/Ping
[realm]: https://realm.io

[JobScheduler]: https://developer.android.com/about/versions/oreo/android-8.0.html#jobscheduler
[WorkManager]: https://developer.android.com/reference/androidx/work/WorkManager

[LocationListener.onProviderDisabled]: https://developer.android.com/reference/android/location/LocationListener.html#onProviderDisabled(java.lang.String)
[LocationListener.onProviderEnabled]: https://developer.android.com/reference/android/location/LocationListener.html#onProviderEnabled(java.lang.String)
[LocationListener.onStatusChanged]: https://developer.android.com/reference/android/location/LocationListener.html#onStatusChanged(java.lang.String,%20int,%20android.os.Bundle)
