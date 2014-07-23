Ideas and Thoughts
==================

This page is a repository for ideas, big and small, that have yet to crystallize fully. Think of it as an ever-evolving brainstorming page. Feel free to add suggestions of your own.


- Add logging
    - Probably use Python's builtin 'logging' module
    - Log to file or to stdout
    - Should be settable via instrumental.conf and run-time functions

- Allow saving of an instrument alias from a running python shell
    - Save given parameters as well as the module containing the driver
    - Gets saved to instrumenal.conf
    - Have 'force' flag to override an existing alias, otherwise don't

- Add unit-testing
    - Will probably need lots of mock objects for impersonating hardware devices. This could add a lot of code...

- Make FakeVISA less awful
    - Settle on a scope one day
    - Could add FakeVISA as a 'wrapper' to PyVISA, a la 'ctwrapper'. However, this might be way too much work, or need to be more low-level than we'd prefer

- Enable easy GUI creation / provide configurable GUIS for common tasks

- Make the 'instrument' function work great. If things get too complicated, perhaps some of the magic can ultimately be supplanted by making it easy to save instrument aliases.
    - Instruments can be very inconsistent. Ideally, we'd like to patch over that inconsistency. However, good documentation is necessary for when that inevitably fails in some cases.
        - In the best case, instruments use VISA and are SCPI-compatible, i.e. they support the '*IDN?' query, and return a comma-separated string
        - Sometimes (see NewFocus Velocity laser) '*IDN?' is not comma-delimited, but otherwise works
        - Some instruments can communicate via VISA (e.g. many RS232 devices like the Burleigh wavemeter), but do not support a standard identification command like '*IDN?'. In this case we maybe have to try a command that it supports and see if it succeeds and the returned string makes sense.
        - Some VISA-supported devices require special termination characters, and some devices even have settable termination characters so they're not even always the same for a given device.
            - Is there a way, even if a bit hackish, to determine the termination characters? For returned messages, could probably read until one of the common termination characters like <CR> or <LF>, see if there's a pair of them, etc. This could be worse if the termination chars pose a problem when *sending* a message to the device. Then we'd have to try multiple termination styles for each message we send.
        - Certain devices support multiple interfaces. This has showed up, e.g. when I use my TDS3032 scope via TCPIP, while Chris uses RS232. So, we can't necessarily assume a single type of interface for a given instrument model, it must play nicely with all of them.
        - Most other instruments have drivers that use some external driver API that we wrap via ctypes. These probably require the use of instrument-specific params, e.g. ueye_cam_id. Once we've done a bunch of these, it would be good to take a step back and see if we can use a more user-friendly approach, e.g. using a general 'serial' param rather than 'ueye_serial'.

- A heavily-related topic is listing all accessible instruments(and telling the user what they are)
    - The user (via the config file or the `instrument` function) provides a set of keyword params that (hopefully) uniquely define the instrument. The system then tries to find the right driver module/class to use for those params.
    - Basically, we use a brute-force approach. Load a module, call its `_instrument` function on the parameter dict, if it succeeds then we're done. If it raises an exception, we go on to the next module and repeat. This works and could be reasonably robust. However, it has at least one issue:
        - Modules get loaded even if they are unneeded. This could be potentially costly if the module loads a driver, or e.g. starts up VISA or a FakeVISA connection.
        - Actual bugs that cause exceptions in per-module code are not reported to the user. Instead, the user is just told that 'no matching instrument was found' even though it should have been.
    - So, I've (hackily) augmented this approach by putting in 'drivers/__init__.py' a listing of what params each module supports. That way, if required params are missing, we know that the module cannot possibly successfully create an instrument object. Some issues with this:
        - This adds complication for those writing driver modules. Ideally, creating driver modules should be as simple as possible so that contributors are not discouraged
        - It decouples per-module code from the actual module. This is unsatisying from an elegance standpoint, but has the practical effect that the module and its code int 'drivers/__init__.py' may easily go out of sync
        - There is a difficult tension between making 'nice', generic param keywords (from a user's perspective), and ones that are module-specific and therefore enable a more efficient and simple implementation.
    - One hack around all of this is providing a 'module' param which specifies the driver directly. It's not great, but also not terrible for the user, and is trivial to implement. However, it's not useful for `list_instruments()`

- Look into CFFI. Maybe it is a better alternative to ctypes for wrapping drivers.

- NI-DAQmx
    - How should we address channels? NI uses a path-like syntax, e.g. 'dev0/ai0'. Using context, we can determine the device name and the type of channel (i.e. 'ai') in most (all?) cases. This means we could just use ints to label the channels. However, using strings like 'ai0' could be much better for code readability.
    - Probably the best solution is to allow both more and less explicit addressing modes. If info is missing, we fill it in with the guessed value.
    - However, what do we return from something like `get_AO_channels`? The fullname or an abbreviation? Maybe the abbreviation (e.g. 'ai0') by default, and have a flag enabling the fullname.
    - Digital I/O introduces the concept of 'lines' as well.
    - DAQmx also supports a wildcard-type syntax for specifying multiple channels/ports in one string. Should we support this?
    - Should we have objects representing a channel like AI, AO, DI, DO, etc.? Then you could do something like inst.ai0.read().