# Registration desk 
## HR requirements
To maximize registration desk throughput you're going to need roughly 1 person per 50 customers, if you want to complete registration process in about 1 hour, give or take a few minutes. However if you are using QR code scanning features extensively this requirement may be significantly lowered, because QR scanners speed up registration process.

## Technical requirements
The following items are **required** at registration desk.
* wireless internet connection with a 3G backup connection (in general, reasonable 3G connection is absolutely sufficient for the system to work)
* 2-4 tables (depending on your event size you may need more)
* fast laser/led printer 
* normal paper
* thick/laminated paper for bib numbers
* paper cutter
* 1-2 notebooks
* iOS devices (either iPhone or iPad) equipped with cameras for all registration desk staff without computers with [danceConvention.net mobile app](https://itunes.apple.com/us/app/danceconvention.net/id896174352) installed
* additional notebooks or tablets available to customers if you allow self-registration at the event

## Process description
### Fast Track
**Fast Track** is used for already pre-registered customers **without performing any change to their registration**. Those who manage fast track should usually split alphabetically, for example.
 * Person A handles customers with last names beginning with A-I
 * Person B handles customers with last names beginning with J-P
 * Person C handles customers with last names beginning with R-Z

Every staff person at fast track should use iOS device with danceConvention.net mobile app. Mobile app allows staff to locate registration (either by last/fist name or QR code), check pending amount, receive cash and record this amount in the system.

Every staff person on the Fast Track should have STAFF_REGDESK permission for the event.

### Normal Track
**Normal Track** is managed by registration staff with notebooks (of course they should have relevant staff access to the event, at least STAFF_REGDESK).

On the Normal Track staff performs changes in the system if necessary and may receive payments as well.

### Self Registration
You can switch on **Kiosk Registration Mode** so those who did not pre-register will have an opportunity to register themselves and thus will not require attention of registration desk staff. Then they may proceed to the **Fast Track**

To use Self Registration you need a number of notebooks/tablets publicly available to customers at registration location. Those devices should have a browser with special URL opened and decent Internet connection.

# Contests

For fast competition management we **strongly recommend** using system-generated bib numbers with QR codes. It takes about 5 seconds to check in competitor using QR code scanner. So for huge divisions like Novice it can really make your life a lot easier.

All persons responsible for contest check-in must have iOS devices with danceConvention.net app installed and STAFF_CONTEST_CHECKIN permission granted.

If you decide not to use QR code check-in, you may print out check-in sheet from the system and check competitors in manually.
