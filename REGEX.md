# REGEX Cheat Sheet

A compact reference for finding structured data with GNU <code>grep</code>, <code>awk</code>/<code>gawk</code>, and <code>cut</code>.

Most examples use extended regular expressions (ERE):

    grep -Eino 'PATTERN' file

## Core REGEX Syntax

| Token | Meaning | Example |
|---|---|---|
| <code>^</code> / <code>$</code> | Start / end of line | <code>^ERROR$</code> |
| <code>.</code> | Any single character | <code>c.t</code> |
| <code>[abc]</code> | One listed character | <code>[Yy]es</code> |
| <code>[^abc]</code> | One character not listed | <code>[^0-9]</code> |
| <code>[a-z]</code> | Character range | <code>[A-Za-z0-9]</code> |
| <code>*</code> / <code>+</code> / <code>?</code> | 0+, 1+, or 0–1 repeats | <code>[0-9]+</code> |
| <code>{n,m}</code> | Repeat from n to m times | <code>[0-9]{2,4}</code> |
| <code>()</code> | Group expressions | <code>(ab)+</code> |
| <code>\|</code> | Match either side | <code>error\|warning</code> |
| <code>[[:space:]]</code> | POSIX character class | Also: <code>digit</code>, <code>alpha</code>, <code>alnum</code>, <code>xdigit</code> |

Escape literal metacharacters with a backslash, such as <code>&#92;.</code> for a literal period.

## grep Flags

| Flag | Purpose |
|---|---|
| <code>-E</code> | Extended regex: enables <code>+</code>, <code>?</code>, <code>{}</code>, grouping, and alternation. |
| <code>-P</code> | Perl-compatible regex (GNU grep); enables <code>&#92;d</code>, lookarounds, and other PCRE features. |
| <code>-i</code> | Ignore case. |
| <code>-o</code> | Print only the matching text. |
| <code>-n</code> | Show line numbers. |
| <code>-r</code> / <code>-R</code> | Search directories recursively; <code>-R</code> follows symlinks. |
| <code>-I</code> | Ignore binary files. |
| <code>-v</code> | Print lines that do not match. |
| <code>-w</code> / <code>-x</code> | Match a whole word / whole line. |
| <code>-c</code> / <code>-l</code> | Count matching lines / list matching filenames. |
| <code>-m N</code> | Stop after N matching lines. |
| <code>-A N</code>, <code>-B N</code>, <code>-C N</code> | Show lines after, before, or around each match. |

    grep -ErInI --include='*.log' 'error|failed' /var/log
    grep -Eo '[0-9]{1,3}(\.[0-9]{1,3}){3}' access.log

## awk and gawk

<code>awk</code> and <code>gawk</code> use POSIX ERE. Match with <code>~</code>, reject with <code>!~</code>, or use <code>match()</code>. They do not use PCRE lookarounds or <code>&#92;d</code>.

| Flag / Feature | Purpose |
|---|---|
| <code>-F REGEX</code> | Set the input field separator; unlike <code>cut</code>, this may be a regex. |
| <code>-v name=value</code> | Pass a variable into the program. |
| <code>-f script.awk</code> | Read the awk program from a file. |
| <code>IGNORECASE=1</code> | gawk: make regex matching case-insensitive. |
| <code>--posix</code> | gawk: use strict POSIX behavior. |
| <code>--lint</code> | gawk: warn about questionable or nonportable code. |

    awk -F',' '$3 ~ /ERROR|WARN/ {print NR, $1, $3}' events.csv
    awk '$0 !~ /^[[:space:]]*#/ {print}' config.txt
    gawk -v IGNORECASE=1 '/error|warning/ {print NR, $0}' app.log

## cut Flags

<code>cut</code> does not support regex. Its delimiter is one character. Use <code>awk -F REGEX</code> when separators vary.

| Flag | Purpose |
|---|---|
| <code>-d CHAR</code> | Set the delimiter. |
| <code>-f LIST</code> | Select fields, such as <code>1,3</code> or <code>2-5</code>. |
| <code>-c LIST</code> | Select character positions. |
| <code>-b LIST</code> | Select byte positions. |
| <code>-s</code> | Suppress lines without the delimiter. |
| <code>--complement</code> | Select everything except the requested fields/positions. |
| <code>--output-delimiter=STR</code> | Change the output delimiter. |
| <code>-z</code> | Treat NUL, not newline, as the record separator. |

    cut -d: -f1,7 /etc/passwd
    cut -d, -f2-4 --output-delimiter=' | ' report.csv
    cut -c1-12 logfile.txt

## Top 20 Practical REGEX Patterns

Use these with <code>grep -Eio 'PATTERN' file</code>. Add <code>-r</code> to search a directory.

| # | Find | ERE Pattern |
|---:|---|---|
| 1 | Email address | <code>[[:alnum:]._%+-]+@[[:alnum:].-]+&#92;.[[:alpha:]]{2,}</code> |
| 2 | US phone number | <code>(&#92;+1[ .-]?)?&#92;(?[0-9]{3}&#92;)?[ .-]?[0-9]{3}[ .-]?[0-9]{4}</code> |
| 3 | ISO date | <code>[0-9]{4}-(0[1-9]\|1[0-2])-([0-2][0-9]\|3[01])</code> |
| 4 | US date | <code>(0?[1-9]\|1[0-2])[-/](0?[1-9]\|[12][0-9]\|3[01])[-/]([0-9]{2}\|[0-9]{4})</code> |
| 5 | 24-hour time | <code>([01][0-9]\|2[0-3]):[0-5][0-9](:[0-5][0-9])?</code> |
| 6 | IPv4 address | <code>(25[0-5]\|2[0-4][0-9]\|[01]?[0-9][0-9]?)(&#92;.(25[0-5]\|2[0-4][0-9]\|[01]?[0-9][0-9]?)){3}</code> |
| 7 | MAC address | <code>[[:xdigit:]]{2}(:[[:xdigit:]]{2}){5}</code> |
| 8 | HTTP/HTTPS URL | <code>https?://[^[:space:]]+</code> |
| 9 | Domain name | <code>([[:alnum:]]([[:alnum:]-]{0,61}[[:alnum:]])?&#92;.)+[[:alpha:]]{2,}</code> |
| 10 | Filename with extension | <code>[[:alnum:]_.-]+&#92;.[[:alnum:]]{1,10}</code> |
| 11 | Image file | <code>[^/[:space:]]+&#92;.(jpg\|jpeg\|png\|gif\|webp\|svg)</code> |
| 12 | Document file | <code>[^/[:space:]]+&#92;.(pdf\|docx?\|xlsx?\|pptx?\|odt\|ods\|txt\|csv)</code> |
| 13 | Archive file | <code>[^/[:space:]]+&#92;.(tar(&#92;.(gz\|bz2\|xz))?\|tgz\|zip\|rar\|7z)</code> |
| 14 | Absolute Linux path | <code>(/[^/[:space:]]+)+/?</code> |
| 15 | UUID | <code>[[:xdigit:]]{8}-[[:xdigit:]]{4}-[[:xdigit:]]{4}-[[:xdigit:]]{4}-[[:xdigit:]]{12}</code> |
| 16 | SHA-256 hash | <code>[[:xdigit:]]{64}</code> |
| 17 | MD5 hash | <code>[[:xdigit:]]{32}</code> |
| 18 | Hex color | <code>#[[:xdigit:]]{3}([[:xdigit:]]{3})?</code> |
| 19 | Version number | <code>v?[0-9]+&#92;.[0-9]+(&#92;.[0-9]+)?</code> |
| 20 | CVE identifier | <code>CVE-[0-9]{4}-[0-9]{4,7}</code> |

These patterns identify common formats; they do not prove that every matched value is valid or reachable.

## Quick Examples

    grep -Eio '[[:alnum:]._%+-]+@[[:alnum:].-]+\.[[:alpha:]]{2,}' contacts.txt
    grep -ErIio '[^/[:space:]]+\.(jpg|jpeg|png|gif|webp|svg)' .
    grep -Eo 'CVE-[0-9]{4}-[0-9]{4,7}' report.txt
    gawk -v IGNORECASE=1 '$0 ~ /failed|denied/ {print NR ": " $0}' auth.log

## References

- [GNU grep manual](https://www.gnu.org/software/grep/manual/)
- [GNU awk manual](https://www.gnu.org/software/gawk/manual/)
- [GNU cut manual](https://www.gnu.org/software/coreutils/manual/html_node/cut-invocation.html)
