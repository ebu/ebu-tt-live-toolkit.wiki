Here are some terms used when discussing timing that may not be obvious at first...

**Specified begin and end times** The values of the `begin` and `end` attributes on elements - also used to indicate in a boolean sense _if_ begin or end times were specified. Note that they are relative to a _syncbase_ which is defined by the parent element in our case. From TTML.

**Computed times** The computed begin and end times for any given _element_, on the document instance's timeline, having done all the maths on sync bases, nested timed elements etc. From TTML.

**Resolved activation times** The effective entry and exit points for the _document_ on the document instance's timeline having resolved them according to the rules in Tech3370 section §2.3.1.1 and §2.3.1.2. Depends not only on what is in the document but also when the document is available, the sequence number, and other documents already available in the sequence.

Here's an example:

```xml
<body begin="00:22:33" end="00:22:40">
<div>
<p>
<span>Some text</span>
<span begin="00:00:03">Another line of text</span>
</p>
</div>
</body>
```

Make this have availability time of `"00:22:34"` for the sake of the example.

The `body` and the second `span` have _specified_ begin times; the `body` has a specified end time.

The _computed_ begin time of the first `span` is `"00:22:33"` and its computed end time is `"00:22:40"`.
The computed begin time of the second `span` is `"00:22:36"` and its computed end time is `"00:22:40"`. This is because it begins 3 seconds after its syncbase, which is set by the `p` as being the same as the syncbase of the `div` which is the `begin` time of the `body`.

The earliest computed begin time is therefore `"00:22:33"`, however the availability time is later, so the _document resolved begin time_ is `"00:22:34"`. This does not change the syncbase.

The latest computed end time is `"00:22:40` and we are not aware of any later documents in the sequence (i.e. with a greater sequence number) so the document resolved end time of the document is `"00:22:40` in this case.
