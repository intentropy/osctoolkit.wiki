
***
<h1>OSC Whispers</h1>
OSC Whispers is an Open Sound Control message forwarding program.  OSC Whispers will redirect OSC messages as defined by a file passed in as an argument. 
<p>

<code>$ ./oscwhispers.py -f [FILENAME] [FILENAME]</code>

See help page for extra documentaion.
<br>
<code>$ ./oscwhispers.py -h</code>

<p>
<h2>OSC Whispers file syntax</h2>
An OSC Whispers file is an ASCII text file.  The syntax for each line of an OSC Whispers file can be broken down into 3 sections, the Path Prefix, a Truncation Indicator, and the Forwarding Addresses.  
<p>
<h3>Path Prefix</h3>
The Path Prefix is essentially the top level directory of an OSC messages path that has been sent to OSC Whispers.  
<p>

<code>/PREFIX/foo/bar</code>
<p>
In the example above, the /PREFIX is the Path Prefix.  The Path Prefix of a message sent to OSC Whispers is used to determine where the message is to be forwarded.
<p>
<h3>Truncation Indicator</h3>
A Truncation Indicator is used to determine whether or not OSC Whispers will remove the Path Prefix of a message, before it is sent on to its Forwarding Addresses.  The Truncation Indicator is either a plus symbol (+), or a minus symbol (-).  
<p>

A plus symbol will not truncate the path prefix before forwarding the message onto the Forwarding Addresses.  Sending a message with the path <i>/foo/bar</i> to OSC Whispers while the loaded file contains the line:
<p>

<code>/foo + 127.0.0.1:9000</code>
<p>
will forward <i>/foo/bar</i>  as the OSC path to localhost on port 9000
<p>
A minus symbol will truncate the path prefix before forwarding the message onto the Forwarding Addresses.  Sending a message with the path <i>/foo/bar</i> to OSC Whispers while the loaded file contains the line:
<p>

<code>/foo - 127.0.0.1:9000</code>
<p>
will forward <i>/bar</i> as the OSC path to <i>localhost</i> on port <i>9000</i>
<p>

<h3>Forwarding Addresses</h3>
The Forwarding Addresses indicate the IP and Port of the devices that OSC Whispers will forward an OSC message to.   The IP and Port are separated by a semi-colon.
<p>
<i>127.0.0.1:9000</i> will forward a message to localhost on port 9000
<p>

<h3>Path Replacement</h3>
If a Forwarding Address contains a path in the rules, then the path of the OSC message will be changed to this path before forwarding on to the address.  
<p>
For an example, if a rule in the OTW file is the following:
<br>
<code>/foo    -    127.0.0.1:9000/bar</code>
<br>
And a message with the path prefix /foo is sent to port 9000 in the loop back address or 127.0.0.1, then the received message will have the path /bar instead.  This will work regardless of the truncation indicator.  A truncation indicator will still be expected in the rule; however, this will only apply to the Forwarding Addresses in the rule that do not contain Path Replacement.

<h2>example.otw</h2>
There is an example OSC Whispers file included called <a href="https://github.com/ShaneHutter/osctoolkit/blob/master/example.otw">example.otw</a>