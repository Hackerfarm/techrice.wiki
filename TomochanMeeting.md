## Status

* No progress on the outdoor testing
* No progress on the cost-down saboten
* Sonar sensor now works with the Saboten but consumes power while the saboten is in idle.
* PulseIn issue corrected
* SD-Card logging: works on Saboten, needs to be done on Arashi
* A forum has been installed on techrice.jp but is not functionnal yet
* Test plan: no progress
* Contact list: a mailchimp server has been installed and some people started registering to the newsletter. No newsletter has been sent yet.
* Facebook page has been reactivated
* Time exchange protocol for the Saboten is not here yet. NTP is implemented on the Arashi.

## Discussion

We need to add a way to break the supply of the sonar while in idle mode. A transistor can be placed on the Vcc or the ground of the sonar and controlled through a GPIO. Halfdan said that he tried that but that current was still leaking but he hasn't investigated it in depth. It could be the pull-up resistors of the GPIO allowing it. 

We will try using the issue+milestone tracker to keep track of the todo list, instead of these wiki pages. Let's decide at the next meeting if it is sufficient.

With the outdoor testing becoming possible, it would really be worthwhile to have a second saboten board to do tests without interrupting the outdoor tests.

## Next deadline: Usagi-chan

Date: April 6th. 

**Technical**
* Idle mode for sonar
* Antenna connector
* Outdoor deployement
* Deployement at Yoshiki's place
* Have a second Saboten (or more) for simultaneous development and deployment

**Management**
* Come up with a test plan
* Try to switch to issue tracker of deadlines tracking