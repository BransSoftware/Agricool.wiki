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
* soilQuality (bad, average, good) [optional]
* waterDrainage (bad, average, good) [optional]
* rocksQuantity (none, some, lots) [optional]
* animalDamageRisks (none, some, lots) [optional]
* climateDamageRisks (none, some, lots) [optional]

## CultureCycle:
* **Plot*** cultivatedPlot
* Date startDate
* Date endDate
* bool isComplete
* List of **Operation**
* List of **Event**
* **Harvest** harvest
* int costSum (€)
* int incomeSum (€)
* int estimatedCost (€) [optional] - the estimation is made at start, and we want to see the difference at the end
* int estimatedIncome (€) [optional] - same comment as estimatedCost 
* String openComment

## Operation:
* Date operationDate
* int duration (hour)
* Enum operationType (Soil Treatment, Sowing, Plant Treatment, Harvest)
* List of **Tool** toolUsed
* List of int toolUseDuration (hours)
* List of **Product** productUsed
* List of int productQuantities (depending on products)
* int operationCost (€)
* String openComment