## v5 performance troubleshooting

A number of users with legacy databases who upgrade to v5 from previous versions have reported a problem in which weewx performance is 'very' slow after upgrading to v5.

These are generally users of the Belchertown skin with many years of data and a database that originated prior to weewx v4.

### What is happening

WeeWX v5 now calculates any derived elements that are referenced in skins and extensions which are not natively saved in the database.  These calculations can be 'very' slow for large amounts of data and many such fields.   The effect is that it takes a 'long' time for the skins to process, possibly exceeding the archive period which can cause side effects like database locked errors.

Typically users notice that their skins are not updating or the system is running very slow with the cpu maxed.

This is documented in Belchertown issue 924 in the Belchertown github repo [(link)](https://github.com/poblabs/weewx-belchertown/issues/924)

### The fix

The fix is to add any missing columns to the database so that no such calculations are needed at all.

Simply put, there are two general options:
* add the missing columns
* or switch to the newer wview-extended database
