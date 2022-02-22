
    blockCheck(): null

Checks if the current user is blocked. If no, the script is allowed to continue. If the user is blocked, a message is outputted and the script is halted.

You can also check it by doing (assuming this source file is in the root directory of the project):
 
    function isBlocked(string $user) { return file_exists(__DIR__ . '/data/accounts/' . cleanFilename($user) . '/ban.txt';

The message (by default) is:

    <p>I'm sorry, but it appears that you have been blocked. <a href="banned.php">Click for more details.</a> Thus, content creation has been restricted. However, you are still allowed to edit your own profile.</p>

It means exactly what it says: the user cannot post any content except a profile.

It is best to use this right before a form to submit content, such as:

    // SOME CONTENT
    blockCheck();
    ?><form action=...