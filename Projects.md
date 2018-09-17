# Verisure
# Worx
Plan is to make a binding communicating with a Worx lawnmower.

First step is to just parse the json-files and create a couple of channels to display data. 

Second step to be able to control some settings of the lawnmower.

### data-channels
* status 
* Alarms (parsed from a list)
* Battery level
* Worked hours
* if possible, ackumulated work hours

### set-channels
* Start/stop mowing
* Scheduled starttime (list weekday)
* Scheduled runtime (per day as well)
* Total area (100kvm)
* Number of areas (1-4)
* Size of Areas (%)
* Next Area to cut (bit complicated, two elements, one a list with areas representing size (10 places, 1 slot for each 10%)) and one a value that tells which position in the list the mower is going to.

... tbc
# Volvo (canceled, seems to be someone working on it)
# SRV
Found a way to get information for a specific address.
Will assume there is only one address to check, will need three different items:
* Restavfall
* Sortera hemma, fyrfack kärl 1
* Sortera hemma, fyrfack kärl 2

Svaret kommer iform av en html-sida:
`
<div class="collectDescr type-2 clearfix">
<h3>Sortera hemma, fyrfack k&#228;rl 1</h3>
                    <p>Varannan vecka j&#228;mn fredag</p>
                    <ul class="upcommingPickups">
                        <li>fredag 21 sep</li>
                        <li>fredag 05 okt</li>
                        <li>fredag 19 okt</li>
                        <li>fredag 02 nov</li>
                    </ul>
                </div>
`


