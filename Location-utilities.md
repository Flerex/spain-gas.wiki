# Location utilities
Spain Gas provides some geolocation utilities to work with geographical locations. With them you can access to **decimal and degrees** form easily, as well as obtain already normalized strings for the degrees representation.

## Location
The `Location` object is returned in the context of geographical coordinates. This simple object provides access to the decimal latitude and longitude, as well as tools to convert to degrees and to retrieve the normalized degrees form.

### Properties
- `latitude`: A float representing the decimal latitude of the location.
- `longitude`: A float representing the decimal longitude of the location.

### Methods
- `toDegrees()`: Returns an instance of `DegreesLocation`.

## DegreesLocation

The `DegreesLocation` object is only accessible through the `toDegrees()` method of a `Location` object.

### Properties
- `latitude`: A DegreesCoordinate object representing all parts of the degree representation of the latitude coordinate.
- `longitude`: A DegreesCoordinate object representing all parts of the degree representation of the latitude coordinate.

## DegreesCoordinate
The `DegreesCoordinate` class represents **one** coordinate in degrees form. You can use this class to obtain every component of the degree representation or to obtain a normalized string.

Take into consideration that the degrees form cannot be as precise as the decimal representation.

### Properties
- `degrees`: An integer representing the degrees component.
- `minutes`: An integer representing the minutes component.
- `seconds`: An integer representing the seconds component.

### Methods
- `normalize()`: Returns a string of the form `<degrees>º <minutes>' <seconds>" <descriptor>`. For example: `10º 10' 10" N`.


## Usage example
```php
use Flerex\SpainGas\Dtos\GasStationLocation;
use Flerex\SpainGas\Enums\Fuel;
use Flerex\SpainGas\Enums\ServiceType;
use Flerex\SpainGas\GasApi;

$stations = GasApi::locateGasStations()
    ->serviceType(ServiceType::SELF_SERVICE())
    ->fuel(Fuel::DIESEL_A())
    ->get();

/** @var GasStation $station */
$station = $stations[0];

$decimalLatitude = $station->location->latitude;

$minutesLatitude = $station->location->toDegrees()->latitude;

$normalizedFormLatitude = $station->location->toDegrees()->latitude->normalized();
```
 

