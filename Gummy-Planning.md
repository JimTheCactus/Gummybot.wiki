So the current tack on the dev branch is to use multiple IRSSI script files to build up a bot. Kludgey, I know, but effective and not so mired down in API learning as the POE approach, making it ideal for hitting the 3.0 objective faster.

This, however, requires some thinking and documentation. Architecturally the bot will be made of a set of event handlers and a central dispatch. The central dispatch will be responsible for listening for bot commands, ferrying them to the event stream, and managing the central data stores.

First, and most important one is the introduction of a new signal and it's associated syntax:

    "gummy command" SERVER_REC, WINDOW_REC, DATASTORE_REC, char *target, char *nick, char *data

This mirrors exactly the current arguments passed to commands with the exception of the DATASTORE_REC. This will be a blessed reference to the current central data store.

This also then requires the definition of the data store. The data store itself will follow the following rules:
* There will always be a channels member in the data store. Any channel specific data should be stored under the lowercase equivalent of the channel name. I.E. `$datastore->{channels}->{'#mlp-atg-alumni'}->{'last_active'}`
* Any data that is unique to a single module should be stored in the modules member of the data store. Good practice would be to store it under your module's name I.E. `$datastore->{modules}->{activity_tracker}->{'enabled'}`
* Module data that is channel specific and not shared should be stored in the modules member of the channel. I.E. `$datastore->{channels}->{'#mlp-atg-alumni'}->{modules}->{activity_tracker}->{$nick}`

Past the central datastore, intermodule communication should be limited wherever possible to only events. This means that you should not depend on the fixed name of a module to call it's internal routines. Also important to remember is that IRSSI is going to load stuff in whatever order. It's important to check to make sure what you want is available and assume your events may go into oblivion. 