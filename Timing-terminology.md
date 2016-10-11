Here are some terms used when discussing timing that may not be obvious at first...

**Specified begin and end times** The values of the `begin` and `end` attributes on elements - also used to indicate in a boolean sense _if_ begin or end times were specified. Note that they are relative to a _syncbase_ which is defined by the parent element in our case. From TTML.

**Computed times** The computed begin and end times for any given _element_, on the document instance's timeline, having done all the maths on sync bases, nested timed elements etc. From TTML.

**Resolved activation times** The effective entry and exit points for the _document_ on the document instance's timeline having resolved them according to the rules in Tech3370 section §2.3.1.1 and §2.3.1.2. Depends not only on what is in the document but also when the document is available, the sequence number, and other documents already available in the sequence.

