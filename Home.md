Welcome to the index.html wiki!
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html401/loose.dtd">
<html lang="en">
<head>

<meta http-equiv="content-type" content="text/html; charset=ISO-8859-1">
<meta http-equiv="Content-Style-Type" content="text/css">
<meta http-equiv="reply-to" content="&#97;&#108;&#109;&#110;&#101;&#116;&#64;&#97;&#108;&#109;&#110;&#101;&#116;&#46;&#100;&#101;">
<meta http-equiv="language" content="en">
<meta name="description" content="HQ9+ online interpreter">
<meta name="author" content="Wolfgang Ells&auml;sser (http://www.ellsaesser.de)">

<style type="text/css">
<!--
  pre { font-family:monospace; color:yellow; background:#3A3C69; border-color:red; border-style: solid; border-width: 2px; padding: 25px; }
-->
</style>

<title>HQ9+ online interpreter</title>
</head>

<body>
<h1>HQ9+ online interpreter</h1>
<div>version 0.81 <small>2013-08-17: typo fixed</small></div>

<h2>what is this?</h2>
<div>
This is an online implementation of the <a href="http://www.cliff.biffle.org/esoterica/hq9plus.html">HQ9+</a>. This <a href="http://www.esolangs.org/wiki/Esoteric_programming_language">esoteric programming language</a> was developed by <a href="http://www.cliff.biffle.org/">Cliff L. Biffle</a> in 2000-2001.<br>
The PHP implementation was realized by <a href="http://www.ellsaesser.de">Wolfgang Ells&auml;sser</a><br>
</div>

<h2>HQ9+ source code input</h2>
<div>
<form method="post" action="hq9plus.php"><textarea name="sourcecode" rows="10" cols="80"></textarea><br><input type="submit" value="&nbsp;&nbsp;run program&nbsp;&nbsp;"></form>
</div>
<h2>HQ9+ interpreter output:</h2>
<pre></pre><h2>examples</h2>
<div>
<form method="post" action="hq9plus.php">
<input type="hidden" value="H" name="sourcecode">
<input type="submit" value="run &raquo;hello world&laquo; program">
</form>
<br>
<form method="post" action="hq9plus.php">
<input type="hidden" value="Q" name="sourcecode">
<input type="submit" value="print own sourcecode">
</form>
<br>
<form method="post" action="hq9plus.php">
<input type="hidden" value="9" name="sourcecode">
<input type="submit" value="print the complete canonical lyrics to &raquo;99 Bottles of Beer on the Wall&laquo;">
</form>
<br>
<form method="post" action="hq9plus.php">
<input type="hidden" value="+" name="sourcecode">
<input type="submit" value="increment the accumulator">
</form>
</div>

<h2>complete language reference</h2>
<div>
H &ndash; prints "Hello, world!"<br>
Q &ndash; prints the entire text of the source code file.<br>
9 &ndash; prints the complete canonical lyrics to "99 Bottles of Beer on the Wall"<br>
+ &ndash; increments the accumulator.<br>
<br>
</div>
</body>
</html>
