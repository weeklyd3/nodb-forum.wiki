<pre>cleanFilename(string $name): string</pre>
Cleans a filename to prevent directory traversal attacks.

The replaced characters are:
<pre>space -> "_"
?, /, \, *, |, <, >, " -> "-"</pre>

Example:
<pre>if (file_exists(__DIR__ . '/data/accounts/' . cleanFilename(getname()) . '/user.txt')) 
echo "User " . htmlspecialchars(getname()) . ' exists'));</pre>

See also [[getname()|Function: getname()]].