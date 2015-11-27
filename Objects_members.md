# Objects members

Here are listed the C++ object model of the data elements (linked to the database model).
The GUI objects are described on another wiki page.

## Plot:
_It represents a cultivable area, where may culture cycles will be done throughout the years_
* int plotID
* String name
* int size (m²)
* bool isOwned
* int yearlyRent (€)
* List of **CultureCycle**
* **CultureCycle** *currentCycle  
* String openComment
* soilQuality (bad, average, good) _[optional]_
* waterDrainage (bad, average, good) _[optional]_
* rocksQuantity (none, some, lots) _[optional]_
* animalDamageRisks (none, some, lots) _[optional]_
* climateDamageRisks (none, some, lots) _[optional]_

## CultureCycle:
_It represents complete culture cycle, from soil preparation to harvest. It includes all the operations and the special events which can happen_
* int cycleID
* **Plot*** cultivatedPlot
* int actualCultivatedArea (m²) _- the whole plot may not be used, or some might be lost during the cycle_
* Date startDate
* Date endDate
* bool isComplete
* List of **Operation**
* List of **Event**
* **Harvest** harvest
* int costSum (€) - sum from all operations costs and bad events
* int incomeSum (€) - sum from harvest selling and good events
* int estimatedCost (€) _[optional] - the estimation is made at start, and we want to see the difference at the end_
* int estimatedIncome (€) _[optional] - same comment as estimatedCost _
* String openComment

## Operation:
_It represents an intervention made by the farmer during a cycle. It might require one or more tools, and/or one or more products. _
* int operationID
* Date operationDate
* int duration (hour)
* Enum operationType (Soil Treatment, Sowing, Plant Treatment, Harvest)
* List of **Tool** toolUsed
* List of int toolUseDuration (hours)
* List of **Product** productUsed
* List of int productQuantities (depending on products)
* int operationCost (€) - sum of products used and tool usage (cost per hour * duration)
* String openComment

## Event
* int eventID