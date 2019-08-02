<!-- TOC -->

- [Komponenten](#komponenten)
- [TODO](#todo)
    - [[LocationPlugin]](#locationplugin)
        - [Models](#models)
        - [Dagger](#dagger)
        - [[realm]](#realm)
        - [Location und Proximity Alerts (Geofences)](#location-und-proximity-alerts-geofences)
        - [Ionic native](#ionic-native)
        - [[ShuttlePingLocation]](#shuttlepinglocation)
        - [Actions](#actions)
    - [[PingPlugin]](#pingplugin)
    - [[ShuttlePingLocation]](#shuttlepinglocation-1)
        - [Module in Repositories verschieben ([ShuttlePingLocation])](#module-in-repositories-verschieben-shuttlepinglocation)
        - [Module publizieren](#module-publizieren)
        - [Dokumentation](#dokumentation)

<!-- /TOC -->

# Komponenten

Ein grober Aufbau der Location-Komponenten.
Zeigt die grundlegenden Abhängigkeiten.
Die wichtigsten Punkte sind

- set/config geht durch den `LocationConfigUpdateManager`.
  Dieser sorgt dafür, dass bei einem Update der Konfiguration
  auch die Location Update Requests und die Proximity Alerts
  beim `LocationManager` entfernt und hinzugefügt werden.

- Der `BroadcastReceiver` `StartLocationBR` wird nach dem Neustart des
  Geräts und nach der Aktualisierung der App ausgeführt.
  Er startet die Abfrage von Posisitionen.

- `LocationUpdateBR` und `ProximityAlertBR` speichern die Position bzw. 
  den Geofence-Event in der Datenbank und triggern einen Event zu `JavaScript`.

![Location Komponenten](out/assets/location-components/location-components.svg)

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
- [x] `LocationUpdateManager`
    - [x] Positions updates erfragen
    - [x] Updates für Positionen entfernen
            ggf. Diff speichern und berechnen
    - [x] **Trigger bem aktualisieren der Konfiguration** :exclamation:
        - **Roter Kasten** `LocationConfigUpdateManager`
    - [x] Unit- und Instrumentation-Tests
- [x] `BroadcastReceiver`
    - [x] Events werfen
        - [x] Positions Update
        - [x] Geofence
        - [x] Location Provider enabled (`KEY_PROVIDER_ENABLED`)
        - [x] Location Provider status update (`KEY_STATUS_CHANGED`)
        - ggf.
            - [LocationListener.onProviderEnabled]
            - [LocationListener.onProviderDisabled]
            - [LocationListener.onStatusChanged]
        - [x] Event an `JavaScript` senden
                (`CallbackHandler`, `CallbackHandlerHelper`)
    - [x] Prüfen ob Logik in einen `Job` ausgelagert werden muss
        - [JobScheduler]
        - [WorkManager]
        - [x] `goAsync`
- [x] ForegroundService ❗️ 
- [ ] Unit- und Instrumentation-Tests

### Ionic native

- [ ] Neue Version mit [LocationPlugin] und `LocationRealm` in `master`

### [ShuttlePingLocation]

- [ ] Neues Beta-Release erstellen

### Actions

- [x] setConfig
- [x] getConfig
- [x] requestLocationUpdate
- [x] deleteLocationUpdateRequest
- [x] getLocationUpdateRequests
- [x] requestProximityAlert
- [x] deleteProximityAlert
- [x] getProximityAlerts
- [x] deleteProximityAlertEvents
- [x] getProximityAlertEvents
- [x] pause
- [x] resume
- [x] getLocations
- [x] deleteLocations
- [x] startForeground
- [x] stopForeground
- [x] getLastKnownLocation
- [x] isLocationEnabled
- [x] getAllProviders
- [x] getProvider"
- [x] isProviderEnabled
- [x] readDiagnostics
- [x] onLocationStatusChanged
- [x] onLocationUpdate
- [x] onProviderEnabled
- [x] onProximityAlert

- [x] realm
    - [x] Compact
    - [x] Delete
    - [x] DeleteAll
    - [x] GetDatabaseInformation


## [PingPlugin]

- [x] Dagger Komponente `PingCore`
    - [x] provide `LocationCoreComponent` und dazugehörige Klassen
- [x] Abruf von Positionen ([LocationPlugin]) und setzen im [Ping] entsprechend
    der [PingPlugin-Konfiguration]

## [ShuttlePingLocation]

### Module in Repositories verschieben ([ShuttlePingLocation])

- [ ] Shared
    - [ ] `shared` :fast_forward: `dff-cordova-plugin-shared`
- [ ] Shuttle
    - [ ] `shuttle-core` :fast_forward: `dff-cordova-plugin-shuttle-core`
- [ ] Ping
    - [ ] `ping-core` :fast_forward: `dff-cordova-plugin-ping-core`
    - [x] `ping-plugin` :fast_forward: `dff-cordova-plugin-ping`
- [ ] Location
    - [ ] `location-core` :fast_forward: `dff-cordova-plugin-location-core`
    - [x] `location-plugin` :fast_forward: `dff-cordova-plugin-location`

### Module publizieren

- [ ] Shared
    - [ ] `shared` publizieren 
- [ ] Shuttle
    - [ ] `shuttle-core` publizieren 
- [ ] Ping
    - [ ] `ping-core` publizieren 
    - [ ] `ping-plugin` publizieren 
- [ ] Location
    - [ ] `location-core` publizieren 
    - [ ] `location-plugin` publizieren 

### Dokumentation

- [x] Wikis
- [x] `Usage.md`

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
