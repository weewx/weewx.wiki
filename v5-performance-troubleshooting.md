## v5 performance troubleshooting

### Slow performance after updating to v5

A number of users with legacy databases who upgrade to v5 from previous versions have reported a problem in which weewx performance is 'very' slow after upgrading to v5.

These are generally users with many years of data and a database that originated prior to weewx v4.   Most frequently they are users of the popular Belchertown skin [(link)](https://github.com/poblabs/weewx-belchertown) but other similar skins/extensions could have the same problem.

#### What is happening

WeeWX v5 now calculates any derived elements that are referenced in skins and extensions which are not natively saved in the database.  These calculations can be 'very' slow for large amounts of data and many such fields, especially on slow systems.   The effect is that it takes a 'long' time for the skins to process, possibly exceeding the archive period which can cause side effects like database locked errors.

Typically users notice that their skins are not updating or the system is running very slow with the cpu maxed.

This is documented in Belchertown issue 924 in the Belchertown github repo [(link)](https://github.com/poblabs/weewx-belchertown/issues/924)

#### The fix

The fix is to add any missing columns to the database so that no such calculations are needed at all.

Simply put, there are two general options:
* add the missing columns
* or switch to the newer wview-extended database

See the Belchertown issue 924 link above for description of the commands required.  The WeeWX documentation for the 'weectl database' utility is located [(here)](https://www.weewx.com/docs/5.0/utilities/weectl-database/).  A reminder - the reconfiguration sequence can take quite a while for databases having many years of data.  Doing so offline on a much faster computer is recommended, although it 'will' work eventually on an old raspberry pi.  Be patient.
