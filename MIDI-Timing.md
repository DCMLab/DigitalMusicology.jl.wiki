MIDI time unit conversion is difficult and there are still some things unclear to me.

In a midi file there seem to be 4 time units:
* ticks (used for message times)
* quarter notes
* beats
* seconds (or μs)

Most resources assume quarter notes and beats to be identical, but there are good reasons to believe the contrary:
* they are not the same, conceptually
* the field names in the file header and in events use both terms, but not interchangeably (but then, ticks are also called "pulses" in a specific field name)
* the 4th byte of the time signature meta message allows to set the number of 32th per beat, indicating that this is not always 8.

The relations between the units are defined on one of two possible paths, depending on the ["time division"](http://www.recordingblogs.com/sa/Wiki/topic/Time-division-of-a-MIDI-file) field of the file header:
1. If the field starts with a 0 bit, the rest is interpreted as "pulses per quarter" (ppq) where pulses means ticks. I.e., ticks are defined relative to quarter notes.
2. If the field starts with a 1 bit, the rest is interpreted in two parts as "frames per second" (with some hacky details) and "ticks per frame", so ticks are defined relative to seconds.

In total, there are three kinds of places where the timing unit relations are defined:
* the time division header field (ticks/s or ticks/quarter, see above)
* the [SetTempo message](http://www.recordingblogs.com/sa/Wiki/topic/MIDI-Set-Tempo-meta-message) (μs/quarter), default = 500,000
* the [TimeSignature message](http://www.recordingblogs.com/sa/Wiki/topic/MIDI-Time-Signature-meta-message) (time signature, 32nds per beat), default = 4/4, 8 32nds per beat

The TimeSignature message is most confusing, as it offers two ways to relate beats and note values, either by 32nds per beat (-> beat is arbitrary, but always a multiple of 32nds) or by the denominator of the time signature (traditional, but then why is there another field).

To summarize, we know different relations in these two cases
* time division is "pulse per quarter"
  * ticks/quarter (time division)
  * μs/quarter (SetTempo or default)
  * => ticks/s
* time division is "ticks per second"
  * ticks/s (time division)
  * μs/quarter (SetTempo or default)
  * => ticks/quarter

It remains unclear, whether beats/quarter is:
* always 1
* defined by the TimeSignature denominator field
* defined by the TimeSignature 32nds per beat field.
On the other hand, the "beat" unit seems to appear nowhere else except in the "32nds per beat" field. What does it mean then? This would, however, also explain why most resources use "beats" interchangeably with "quarters", as beats that are not equal to quarters are useless anyway.

[This page](http://www.deluge.co/?q=midi-tempo-bpm) claims, that the last field in the TimeSignature message means "32nds per quarter", which indicates that there is no "beat" concept in MIDI at all. Instead it is about the relation between "written quarter" and "MIDI clock quarter", so increasing the "(written) 32nds per (clock) quarter" speeds up the playback. I am not sure, whether this should be ignored in general, or considered for the relationship between seconds and notated quarters.