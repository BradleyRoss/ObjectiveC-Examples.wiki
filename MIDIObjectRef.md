The MIDIObjectRef type is a pointer to MIDI objects while the MIDIObject type is the actual object.  MIDIObjectRef is defined in CoreMidi/MIDIServices.h as an unsigned 32 bit integer (typedef UInt32 MIDIObjectRef;).  There are several subtypes defined in MIDIServices.h: MIDIClientRef, MIDIPortRef, MIDIDeviceRef, MIDIEntityRef, and MIDIEndpointRef.

Each of these MIDI objects is also identified by a MIDIUniqueID value (typedef SInt32 MIDIUniqueID;).  This value should be unique across the system and will try to remain unchanged over time. (TBR).

The values of properties of these objects can by changed by a series of setter and getter methods.

* extern OSStatus MIDIObjectGetIntegerProperty(MIDIObjectRef obj, CFStringRef propertyID, SInt32 * outValue)

* extern OSStatus MIDIObjectSetIntegerProperty(MIDIObjectRef obj, CFStringRef propertyID, SInt32  value)

* extern OSStatus MIDIObjectGetStringProperty(MIDIObjectRef obj, CFStringRef propertyID, CFStringRef * outValue)

* extern OSStatus MIDIObjectSetStringProperty(MIDIObjectRef obj, CFStringRef propertyID, CFStringRef  value)

* extern OSStatus MIDIObjectGetDataProperty(MIDIObjectRef obj, CFStringRef propertyID, CFDataRef * outValue)

* extern OSStatus MIDIObjectSetDataProperty(MIDIObjectRef obj, CFStringRef propertyID, CFDataRef  value)

* extern OSStatus MIDIObjectGetDictionaryProperty(MIDIObjectRef obj, CFStringRef propertyID, CFDictionaryRef * outValue)

* extern OSStatus MIDIObjectSetDictionaryProperty(MIDIObjectRef obj, CFStringRef propertyID, CFDictionaryRef  value)

In each of the functions, the OSStatus return value is an error code, where a value of zero indicates "no error".  The values that can be used for propertyID are [global constants in MIDI Services ](https://developer.apple.com/documentation/coremidi/midi_services/global_constants?language=objc).  [The error codes
are also defined in the Apple documentation.](https://developer.apple.com/documentation/coremidi/1495156-error_constants?language=objc].