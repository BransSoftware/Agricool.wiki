# Objects members

Here are listed the C++ object model of the data elements (linked to the database model).
The GUI objects are described on another wiki page.

Agricool Version 0.5

## Plot:
_It represents a cultivable area, where may culture cycles will be done throughout the years_
* int plotID
* String name
* int size (m²)
* bool isOwned
* int yearlyRent (€)
* List of **CultureCycle** cultureCycles
* **CultureCycle** *currentCycle  
* String openComment
* soilQuality (bad, average, good) _[optional]_
* waterDrainage (bad, average, good) _[optional]_
* rocksQuantity (none, some, lots) _[optional]_
* animalDamageRisks (none, some, lots) _[optional]_
* climateDamageRisks (none, some, lots) _[optional]_

## CultureCycle:
_It represents complete culture cycle, from soil preparation to harvest. It includes all the operations and the special events_
* int cycleID
* **Plot*** cultivatedPlot
* int actualCultivatedArea (m²) - _the whole plot may not be used, or some might be lost during the cycle_
* Date startDate
* Date endDate
* bool isComplete
* List of **Operation**
* List of **Event**
* **Harvest** harvest
* int costSum (€) - sum from all operations costs and bad events
* int incomeSum (€) - sum from harvest selling and good events
* int estimatedCost (€) _[optional] - the estimation is made at start, and we want to see the difference at the end_
* int estimatedIncome (€) _[optional]_
* String openComment

## Operation:
_It represents an intervention made by the farmer during a cycle. It might require one or more tools, and/or one or more products_
* int operationID
* **CultureCycle*** cycle
* Date operationDate
* int duration (hour)
* int employeeWorkHourCost - _additional cost in case the work is done by an employee_
* Enum operationType (Soil Treatment, Sowing, Plant Treatment, Harvest)
* List of **Tool** toolUsed
* List of int toolUseDuration (hours)
* List of **Product** productUsed
* List of int productQuantities (depending on products)
* int operationCost (€) - _sum of products used and tool usage (cost per hour * duration)_
* String openComment

## Event
_It represents an unexpected event or an extra cost or income not directly coming from the normal operations or harvest. It includes damages caused by animals, weather or man, any fine, subvention, financial compensation, any plant selling out of the regular harvest selling. An event can have an impact on the cultivated area, and a direct financial cost or income (any estimated cost of future harvest lost MUST NOT BE ADDED as they will be calculated through the harvest selling of the actual cultivated area)_
* int eventID
* **CultureCycle*** cycle
* int financialIncome (€)
* int financialCost (€)
* int actualAreaGained (m²)
* int actualAreaLost (m²)
* String eventDescription

## Harvest
_A harvest represents the product harvested from your culture cycle that will be entirely sold. It does not represent the operation that allowed it. The fact of holding some of the harvest to use it as future seeds must be manually done_
* int harvestID
* **CultureCycle*** cycle
* List of String harvestProducts - _Strings might be predefined (Wheat, Corn, Soybean, etc)_
* List of int harvestQuantities
* List of String quantityUnitSymbol - _Strings might be predefined_ (kg, ton, m3, etc)_
* List of int pricePerQuantityUnit (€)
* List of String qualityComment - _Might also be predefined, in accordance with harvested products_

## Tool
_It represents a machine or tractor used to perform an operation. It has a name, a cost per hour (including gas consumption and maintenance cost). Cost might be reworked in next versions_
* int toolID
* String toolName
* int costPerHour(€)
* String toolType _[optional]_

## Product
_It represents a seed, chemical, fertilizer, water or any other product than can only be used once. A product has a name, a quantity unit and a price per quantity unit. The quantity left in stock is not handled in this version. Type and units as well as quantities available might be reworked in next versions_
* int productID
* String productName
* String quantityUnitSymbol 
* int pricePerQuantityUnit (€)
* String productType _[optional]_