The location interface is based on the android sdk.
Please see [Location](https://developer.android.com/reference/android/location/Location) for more information.

![location class diagram](out/assets/location-classes/location-classes.svg)

```ts
interface Location {
  /**
   * Unique id of location.
   */
  id: string;

  /**
   * Estimated horizontal accuracy of this location, radial, in meters.
   */
  accuracy?: number; // float

  /**
   * Altitude if available, in meters above the WGS 84 reference ellipsoid.
   */
  altitude?: number; // double

  /**
   * Bearing, in degrees.
   */
  bearing?: number; // float

  /**
   * Estimated bearing accuracy of this location, in degrees.
   */
  bearingAccuracyDegrees?: number; // float

  /**
   * Latitude, in degrees.
   */
  latitude: number; // double

  /**
   * Longitude, in degrees.
   */
  longitude: number; // double

  /**
   * Speed if it is available, in meters/second over ground.
   */
  speed?: number; // float

  /**
   * Estimated speed accuracy of this location, in meters per second.
   */
  speedAccuracyMetersPerSecond?: number; // float

  /**
   * Name of the provider that generated this fix
   */
  provider?: string;

  /**
   * UTC time of this fix, in milliseconds since January 1, 1970.
   */
  time: number; // long

  /**
   * Estimated vertical accuracy of this location, in meters.
   */
  verticalAccuracyMeters?: number; // float
}
```