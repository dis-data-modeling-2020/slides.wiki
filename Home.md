Welcome to the DIS08 SS 2020 wiki!

## Useful information and FAQ

### grep -E vs grep -P 

There are two versions of grep, a BSD and a GNU version - on MacOS it is usually the BSD version, but git Bash for Windows uses the GNU version (as do Linux distributions). Both variants differ in a few details.

One of these details is that GNU-grep uses the so-called POSIX ("Portable Operating System Interface for uniX") syntax for Regex, while the standard of BSD-grep are the so-called PCRE (Perl-Compatible Regular Expressions).

Some character classes such as `\d` are not part of POSIX, but only of PCRE. In fact, if you use `grep -E '\d\d' *.tsv`, for example, you would see that you would not match two digits in a row as you would like, but two `'d'` in a row.

Possible solutions for git Bash and Linux users are

* using POSIX character classes, which in this case would be `[[:digit:]]`. (more information about this can be found in the [man pages of grep](http://man.he.net/?topic=grep&section=all)),
* use the `-P` instead of `-E` switch - this activates the PCRE Systax, or
* write out the character class as `[0-9]`.

If you are interested, you can find more information about the subtle differences between MacOS (BSD) and Linux (GNU) command line tools e.g. [here](https://ponderthebits.com/2017/01/know-your-tools-linux-gnu-vs-mac-bsd-command-line-utilities-grep-strings-sed-and-find/).