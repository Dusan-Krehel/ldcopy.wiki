<h2>ldcopy</h2>
**ldcopy** is a small program to copy (tree) all shared library of binary program to destination directory or chroot.

<h2>Installation</h2>
<b>Download program with command:</b>

     git clone https://github.com/Dusan-Krehel/ldcopy

And we move into directory with program <code>***cd ldcopy***</code>. Program require to compile have in system <b>gcc</b> compiler

Compile program start with <code>***./configure***</code>. If all is ok, then compile with command <code>***make***</code>End installation with command ***<code>make install</code>****.
<h2>Uninstall</h2>
If You will remove program, use <code>***make uninstall***</code>.
<h2>Usage</h2>
***Example:***
<code>./ldcopy /bin/bash ~/chroot/</code>
