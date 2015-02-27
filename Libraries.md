## Possible Libraries

* IDs and Standardized Numbers - Credit cards, phone numbers, SSNs, etc.
* `` HTML URL Utilities
* Email Address Regex
* Chemical Bonds
* Biology, DNA searching?

## Example

Ultimate HTML URL Regex! Passed down from generation to generation, it grabs any URL even if the person tried to bypass.

```
# The Ultimate URL Regex
# http://stackoverflow.com/questions/520031/whats-the-cleanest-way-to-extract-urls-from-a-string-using-python
URLREGEX = re.compile(r"""((?:[a-z][\w-]+:(?:/{1,3}|[a-z0-9%])|www\d{0,3}[.]|[a-z0-9.\-]+[.‌​][a-z]{2,4}/)(?:[^\s()<>]+|(([^\s()<>]+|(([^\s()<>]+)))*))+(?:(([^\s()<>]+|(‌​([^\s()<>]+)))*)|[^\s`!()[]{};:'".,<>?«»“”‘’]))""", re.DOTALL)
```

Email address regex. We would have our own ultimate email regex for everyone to use,

```
# Grab a phone number 333-333-3333
let phone be repeat 3 digit,
	"-", 
	repeat 3 digit,
	"-",
	repeat 4 digit

let _expression be part1
```