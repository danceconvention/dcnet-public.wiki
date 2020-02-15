# Public REST API

All API methods return JSON data, UTF-8 encoding

## Event information

### List of contests

* https://danceconvention.net/eventdirector/rest/eventinfo/{eventId}/contests

Returns all the information regarding event contests. Information includes contest type which may be used to distinguish between different API calls for random-partnered and permanently-partnered contests.

### List of signups

* https://danceconvention.net/eventdirector/rest/eventinfo/{eventId}/signups

Returns all event signups that were confirmed by participants that don't have 'hide from participants list' setting on.

## Contest signups

### For random-partnered contests

* https://danceconvention.net/eventdirector/rest/eventinfo/signups/{contestId}/follows
* https://danceconvention.net/eventdirector/rest/eventinfo/signups/{contestId}/leaders

Returns list of signed-up leaders or followers for a given contest. Note that you need to check if participant is really admitted (i.e. have a PAID state).

### For pre-arranged couple contests

* https://danceconvention.net/eventdirector/rest/eventinfo/signups/{contestId}/couples

Returns list of couples for a given contest.

### Lists of leaders and followers looking for a partner

* https://danceconvention.net/eventdirector/rest/eventinfo/signups/{contestId}/seeking/leaders
* https://danceconvention.net/eventdirector/rest/eventinfo/signups/{contestId}/seeking/follows

Returns lists of leaders or followers that have set 'looking for a partner' flag in their signup information.
