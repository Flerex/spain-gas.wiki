The LocateGasStations endpoint is accesible through a class that implements the contract `StationLocationBuilder`. An instance of this class is provided by `GasApi::locateGasStations()`.

# Methods available
This builder class has two type of available methods to use:
- Filtering methods: Provide tools to customize the request, filtering the results according to the specified parameters.
- `get()`: Performs the requests and returns the obtained values. This operation is slow, as it has to perform an HTTP request to provide the results.

## Filtering methods

- `province(Province $province)`: Shows gas stations for the specified province. Provinces are static methods of the [Province](https://github.com/Flerex/spain-gas/blob/main/src/Enums/Province.php) enum class. Take a look at that enum to see all available provinces. Take into account that they are methods, not properties! For example, to use the province of Zaragoza you would retrieve it like `Province::ZARAGOZA()`.
- `town(int $town):` Shows gas stations for the specified town. Due to some limitations by the API, the town's ID must be provided. You can find out about a town's ID by using the [Towns endpoint](https://github.com/Flerex/spain-gas/wiki/Towns-endpoint).
- `fuel(Fuel $fuel)`: Shows gas stations with the provided fuel type. Provinces are static methods of the [Fuel](https://github.com/Flerex/spain-gas/blob/main/src/Enums/Fuel.php) enum class. If a fuel filter is provided, its price is also returned.
- `serviceType(ServiceType $serviceType)`: Shows gas stations with the provided service type. Service types are static methods of the [ServiceType](https://github.com/Flerex/spain-gas/blob/main/src/Enums/ServiceType.php) enum class.
- `salesType(SalesType $salesType)`: Shows gas stations with the provided sales type. Sales types are static methods of the [SalesType](https://github.com/Flerex/spain-gas/blob/main/src/Enums/SalesType.php) enum class.



## Returned object
The returned object once `get()` is called is an instance of `GasStation`. The available properties are:

- `id`: The internal ID used to identify this gas station.
- `price`: Price of the fuel. Only provided when filtering by fuel.
- `rank`: The rank of the gas station according too its price. Only provided when filtering by fuel. Rank is an instance of the [Rank](https://github.com/Flerex/spain-gas/blob/main/src/Enums/Rank.php) enum class. 

