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
    accuracy: number;

    /**
     * Altitude if available, in meters above the WGS 84 reference ellipsoid. 
     */
    altitude?: number;

    /**
     * Bearing, in degrees.
     */
    bearing: number;

    /**
     * Latitude, in degrees. 
     */
    latitude: number;

    /**
     * Longitude, in degrees. 
     */
    longitude: number;

    /**
     * Speed if it is available, in meters/second over ground.
     */
    speed?: number;

    /**
     * Name of the provider that generated this fix
     */
    provider: string;

    /**
     * UTC time of this fix, in milliseconds since January 1, 1970. 
     */
    time: number;
}
```