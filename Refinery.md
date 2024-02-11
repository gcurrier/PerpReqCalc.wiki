# Refinery User Guide

## Refinery Tab Guide




## Calculation Methods

### Manual Inputs

The are several variables that must be manually given for the correct calculation of required amounts:

`relation` The displayed relation value found in the _Assignments_ list

`baseName` The facility in which your agent is located

`extensionLevel` The level of your agent's _Refinery_ extension
<br />
<br />
### Automatic inputs 

(inputs that are a result of server level information - hard-coded in this app)

`facilityOptionPoints` Your relation/standing value with regard to the owner of said facility

`facilityBonus`  A value derived based on own corporation values and relations _(not implented...yet)_

`standingPoints` The multiplicative value calculated using the current relation value 

`reqToMake` The number of commodities you wish to make
<br />
<br />

From the listed manual and automatic input variables, the rest of the calculations can be made.
<br />
<br />
1. `extensionPoints` This is simply the level of the **Refinery** extension multiplied by it bonus value (found in the information window of the extension.
```
extensionLevel * extensionBonus
```
2. `standingPoints` Your current relation value, divided by 100 and then multiplied by 20
```
(trunc(relation)/100) * 20
```
3. `facilityPoints` The sum of the `facilityOptionPoints` and `facilityBonus`
```
facilityOptionPoints + facilityBonus
```
4. `additiveComponent` The sum of the first previous-listed values. The result is then truncated to remove the decimal value.
```
truncate(facilityPoints + extensionBonus + standingPoints) //OR

(int)(facilityPoints + extensionBonus + standingPoints)
```
5. `materialMultiplier` A multiplicative factor derived using the `additiveComponent` variable
```
(1+(50/(additiveComponent + 100.0)))
```
<br />
<br />

### Calculating the _required_ and _loss_ values

Using the "first round" of calculations, the final results are made automatically using this variables for each raw material needed (from the value listed under _component_ tab of the commodity's information window):
<br />
<br />
`reqBaseAmt` The base required raw material amount (for a single unit) for the commodity, without modification 

`calcReqBase` The total amount required amount, based on the `reqBaseAmt` mulitplied by the `reqToMake` value
```
reqBaseAmt * reqToMake
```
<br />
<br />

The final results are calculated as follows:
```
calcTotal = max(1,round(reqToMake * reqBaseAmt * materialMultiplier,0))
```
<br />
<br />

`calcLoss` The `loss` value calculated as the difference between _calcTotal_ and _calcReqBase_

```
calcTotal - calcReqBase
```

Finally, the end results will be listed, using `calcTotal` as the total amount of raw materials required to produce the required amount of the selected commodity. The `calcLoss` value will be displayed as the amounted "wasted" during the refinement process.
<br />
<br />

As an example the following conditions are given:
1. 1 Unit Titanium is required
1. The refinement facility is on Hokkogaro Island, ASI Beta Terminal
1. Refinery extension is level 10
1. Relation with ASI is 133 (the actual value is 133.92 as stored in the back-end data source)

```
//manual inputs
relation = 133 (actual is 133.92)
baseName = ASI Beta Terminal
extensionLevel = 10

//derived, automatic inputs
facilityOwnerStanding: trunc(133.92)/100 = 1.33
standingPoints: 1.33*20 = 26.6
facilityOptionPoints: 75
facilityBonus: 0
facilityPoints: 75
extensionPoints: 10 * 15 = 150
additiveComponent: trunc(75 + 150 + 26.6) = 251
materialMultiplier: (1+(50/(251+100))) = 1.142450142

//secondary calculations
reqToMake: 1
reqBaseAmt: 75
calReqBase: (1 * 75) = 75
calcTotal: max(1,(int)round(1 * 75 * 1.142450142)) = 86
calcLoss: 86 - 75 = 11
```
<br />
<br />
To make a single unit of Titanium, based on the given conditions, 86 total Titan ore are required, with a loss of 11.