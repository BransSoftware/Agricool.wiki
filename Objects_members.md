# Objects members

Here are listed the C++ object model of the data elements (linked to the database model).
The GUI objects are described on another wiki page.

## Plot:
* String name
* int size (m²)
* bool isOwned
* int yearlyRent (€)
* List of **CultureCycle**
* **CultureCycle** *currentCycle  
* String openComment
* soilQuality (bad, average, good)
* rocksQuantity (none, some, lots)
* waterDrainage (bad, average, good)
* animalDamageRisks (none, some, lots)
* climateDamageRisks (none, some, lots)

## CultureCycle:
* Date startDate
* Date endDate
* bool isComplete
* List of **Operation**
* List of **Event**
* **Harvest** harvest
* int costSum (€)
* int incomeSum (€)
* int estimatedCost (€)
* int estimatedIncome (€)

## Operation:
* Date operationDate
* int duration (hour)
* Enum operationType (Soil Treatment, Sowing, Plant Treatment, Harvest)
* List of **Tool** toolUsed
* List of int toolUseDuration (hours)
* List of **Product** productUsed
* List of int productQuantities (depending on products)
* int operationCost (€)
* String comment