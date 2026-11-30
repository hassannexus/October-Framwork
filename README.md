# October

A unification layer over the recon, enumeration and exploit-lookup tools
you already trust — `nmap`, `curl`, `whois`/RDAP, `theHarvester`, `gobuster`,
`nikto`, `sslyze`, `ffuf`, `hydra`, `sqlmap`, `searchsploit`, and a Metasploit module lookup — so a
CTF run or an authorized engagement stops being five terminals and a
half-remembered flag syntax, and the time that frees up goes to actually
reading what came back.

October is a platform of modules:

| Module | Status | What it does |
|---|---|---|
| **October Recon** | live | Tick the tools you want, point them at a target, run them with the right syntax. |
| **October Enumeration** | live | Fuzz a path, a form field or a header with `ffuf`, or brute-force a login with `hydra` — against one target:port you pick or carry over from a Recon scan. |
| **October Web** | live | Find and enumerate SQL injection with `sqlmap` — against one target:port, same as Enumeration. |
| **October Exploit** | live | Read-only: match whatever Recon found against Metasploit's module list. |
| **October Cracker** | live | Hash text/files, encode/decode between formats, run classical ciphers, and generate keys/tokens or decode and sign a JWT -- entirely client-side. |

October Cracker is the one module that doesn't wrap an external CLI tool
-- see its own section below for why.

**Linux only. Built and tested against Kali's pre-installed toolset.** It
will not run on Windows -- it shells out to Linux CLI tools directly.

> **Authorized use only.** Only scan systems you own or have explicit
> written permission to test. Port scanning, directory/path fuzzing,
> web vulnerability scanning, credential brute-forcing, SQL injection
> testing, and looking up exploits for systems you don't own may be
> illegal in your jurisdiction.

---

## October Recon

A tool-selection-first wizard: the first step is ticking which of
`nmap` / `curl` / `whois` / `theHarvester` / `gobuster` / `nikto` / `sslyze` you actually want for
this run -- nothing past that point asks about a tool you didn't
select, and a tool that isn't installed shows up disabled with an
install hint rather than failing the scan partway through.

- **Target** -- a single IP, a CIDR block (capped at /24 / 256
  addresses), or a last-octet range (`10.10.10.1-50`). Validated live as
  you type.
- **Nmap** -- three modes: **Live Host Discovery** (which hosts are up,
  no ports), **Port Scanning** (full control over technique, port
  coverage, timing, depth), and a fixed fast **Quick Scan** for
  labs/CTFs. Nmap does exactly one job here: scan, and save the results.
  **There is no NSE `vuln` category and no other vulnerability search --
  that's a deliberate product decision, not a missing feature** (see
  *Exploit lookup, not exploitation* below). `-sC` (nmap's *default*
  script category -- banner/enumeration scripts, not vulnerability
  scripts) is still available where it normally would be; what's gone is
  anything that scores or flags a host as vulnerable.
- **Curl** -- exactly one exposed choice: GET or HEAD. TLS handling is a
  quiet, fixed default (`-k`, since nearly every lab/CTF box serves a
  self-signed cert curl would otherwise refuse outright) -- not
  something the wizard asks about.
- **Whois / RDAP** -- runs both the classic `whois` protocol and RDAP
  (its modern JSON-over-HTTPS replacement) against the target and any
  extra domains you list, and shows them side by side.
- **theHarvester** -- the one tool here that isn't aimed at the target at
  all: it asks public sources (certificate-transparency logs, search
  engines, DNS aggregators) what they already know about a domain --
  subdomains, hosts, IPs, email addresses, ASNs -- without sending the
  target a single packet. That's also why it needs its own required
  domain field rather than reusing the IP target above, and why it runs
  once for the whole scan rather than once per host. **A real
  version-drift problem, measured rather than assumed:** theHarvester
  has reshuffled its own single-letter flags across releases (an older,
  widely-copied cheat sheet's `-r`/`-t`/`-v`/`-g` don't mean what they
  mean in theHarvester's current README), and Kali packages 4.8.2 while
  upstream has since moved well past it -- confirmed directly against
  Kali's own tool page and theHarvester's GitHub release history, not
  assumed. Rather than guess which interface applies, this step only
  uses the flags confirmed stable across both: `-d`/`-b`/`-l`/`-n`/`-c`/`-e`.
  It also parses theHarvester's own live terminal output rather than a
  saved file, for the same reason Hydra does: the file's internal
  structure is exactly the part that's genuinely version-dependent,
  while the terminal's own `[*] <category> found: <N>` convention is
  confirmed stable. The source list is a curated dozen (of the ~50
  theHarvester now ships) picked for needing no API key and being easy
  to describe honestly -- see *Design notes* below for the full
  reasoning.
- **Gobuster** -- a full option wizard (wordlist, threads, extensions,
  cookie/header, toggles), with a plain-English *reason* under each
  option rather than a dry flag definition. **Every result prints,
  unfiltered** -- no hidden 404s, no status-code exclusion -- with what
  each status code actually means next to it, and every discovered path
  is a real clickable link.
- **Nikto** -- checks every web port against Nikto's own database of
  outdated software versions, dangerous/default files and known
  misconfigurations. Read-only, the same guarantee as curl and
  gobuster: it requests and reports, it never submits a payload or
  tries to use anything it finds. Every hit carries Nikto's own numeric
  finding ID and, where Nikto provides one, a reference link, and
  nothing here is scored or color-coded by severity -- a "this might be
  interesting" hit and a real exposure can look identical in Nikto's
  own output, and that distinction needs a human's read, not a badge
  October invented on its behalf.
- **SSLyze** -- connects directly to whichever web ports actually answer
  a TLS handshake (plain-HTTP ports are skipped, with a clear log line
  saying why) and reports the certificate's own trust-chain/hostname
  validation, which protocol versions and cipher suites it accepts, and
  a battery of named, long-known TLS weaknesses (Heartbleed, ROBOT,
  OpenSSL CCS injection, TLS compression, insecure renegotiation,
  missing downgrade protection, TLS 1.3 early data) -- again read-only,
  a handshake and some probing, nothing submitted. **Standard** mode runs
  SSLyze's own full default battery; **Focused** mode runs only the
  specific checks you tick. One scope is honestly incomplete on
  purpose: a certificate's own subject, issuer, validity dates and key
  size aren't parsed or shown -- this project could not confirm their
  modern JSON field names to the same standard as everything else it
  parses, so rather than guess, it says so plainly in the report. This
  app doesn't capture those fields anywhere, including the downloadable
  raw JSON (which holds this app's own parsed findings, not sslyze's
  native output) -- run sslyze yourself against the target if you need
  the full certificate chain.
- **Exploit-DB lookup** -- automatic, not a toggle: whenever a scan
  collects service versions (`nmap -sV`), `searchsploit` runs against
  each one. Read-only search against the local Exploit-DB mirror; it
  returns titles and Exploit-DB IDs, nothing more.

Every stage's live output streams into the browser as it happens over
Server-Sent Events -- you're watching the actual tool output, not a
simulation of it.

#### Multi-host targets

A CIDR block or range is one `nmap` invocation (it understands that
notation natively -- not a loop over hundreds of individual scans).
Every host nmap reports as *up* is listed; the rest of the pipeline
(curl, gobuster, nikto, sslyze, searchsploit) then runs per host, capped at **20 hosts
per scan** to keep a big range from becoming an unbounded campaign --
hosts beyond the cap are still listed as live but marked skipped, in
both the live feed and the report.

#### The report

Each scan produces a self-contained HTML page (its CSS is inline, so it
still works if you copy or email the file away from a running October
server):

- A **risk ring** -- a relative triage score from Exploit-DB hits against
  detected versions, explicitly labeled a triage aid, not a
  CVSS-equivalent rating (there's no NSE vuln-scan signal feeding it
  anymore, by design -- see above).
- One **accordion per host** -- open ports, Exploit-DB matches, web
  recon per port (curl findings, gobuster hits, Nikto findings and
  SSLyze's certificate/protocol/vulnerability results, including each
  tool's own reason text when a stage came back empty on purpose), and
  the whois/RDAP section, and theHarvester's own OSINT section (one
  collapsible category per kind of finding -- hosts, emails, IPs and so
  on -- each with its own count).
- A **print stylesheet** -- `Ctrl+P` / "Save as PDF" gives a light-on-white
  A4 report instead of the dark on-screen theme. Collapsed hosts open
  automatically for the print (and snap back afterwards), and rows are
  kept whole across page breaks.

**Export PDF.** When a scan finishes, the "done" screen offers **Export
PDF** next to *View report*. It's `Ctrl+P` automated: October hands the
report to a real headless Chromium/Chrome on this machine (whichever is
on `PATH`) and downloads what it prints -- same engine, same print
stylesheet. The browser is given a copy of the report with its one
remote reference (the Google Fonts import) removed, so an export makes no
outbound requests -- it works on an isolated lab network, and the text
uses a locally installed monospace font. With no Chromium/Chrome
installed the button is shown disabled with a hint instead of failing on
click. It's offered for the scan you just ran; for an older report, open
its HTML from `reports/` in your browser and use `Ctrl+P`.

The matching raw JSON (`reports/raw/<scan_id>.json`) is saved separately
from the HTML, fully structured -- it's what October Exploit's report
picker (and October Enumeration's target picker) reads to pull in
whatever a past Recon scan found.

## October Enumeration

Same tool-selection-first pattern as Recon: tick `ffuf`, `hydra`, or
both, then point them at **one target:port** -- not a range or CIDR,
since both tools work against a single, already-known endpoint. Pick a
port straight from a past Recon scan's results (every open port is
offered, not just the ones that look like a web service -- Hydra needs
SSH/FTP/SMTP/etc. ports too) or type a target in by hand.

- **ffuf** -- fuzzes any one position in a request independently: the
  URL path, a POST field, a header -- each against its own wordlist, or
  several at once (paired up `pitchfork`-style or combined
  `clusterbomb`-style). This is the piece gobuster can't do: "try every
  password in this list against the login form's password field while
  the username stays fixed" is a field-fuzzing job, not a path-fuzzing
  one. Matchers/filters (status code, response size, word count, line
  count, a body regex), extensions, recursion, threading/rate limiting
  and auto-calibration are all exposed, each labeled with its real flag.
- **Hydra** -- tries a whole username × password space against either a
  login form (`http-post-form` / `https-post-form`, using hydra's own
  `^USER^`/`^PASS^` placeholder syntax) or a plain network login service
  (SSH, FTP, Telnet, SMTP, POP3, IMAP, MySQL, RDP, VNC). Mark the
  username, the password, or both as "fuzz this" against a wordlist --
  Hydra needs at least one. For the two form services, October also
  walks you through the field map (which form field is the username,
  which is the password, which are fixed/hidden values), any extra
  headers the form needs, and the success/failure condition text Hydra
  uses to tell a good login from a bad one.

Findings stream live over the same Server-Sent-Events mechanism Recon
uses, and land as a flat, in-page list once the run finishes -- there's
no HTML/PDF report for Enumeration. A fuzz/brute-force run's useful
output is "here's what matched or what worked," not a host-centric
writeup, so it stays on the page instead of becoming a third report
format to maintain.

**No Metasploit-style one-click launcher to worry about here either --
it just means what you'd expect: `ffuf` and Hydra run with the real
options you set, against the target you named, nothing silently added.**
Hydra in particular is a working credential brute-forcer, not a lookup
tool, so treat it with the same care as any other login-guessing attempt
against a system: expect it to generate real failed-login noise, trip
lockout policies, and show up in logs, same as it would running by hand.

## October Web

One tool, so there's no Tools step at all here -- unlike Recon (4 tools)
and Enumeration (2), Web only ever runs `sqlmap`, and a single mandatory
checkbox in front of it would just be an extra click with no real choice
behind it. Point it at **one target:port** -- picked from a past Recon
scan's open ports or typed in by hand, same as Enumeration -- then walk
through the request sqlmap should test, how aggressively, and what to
enumerate once it finds something:

- **Request** -- path, method (GET/POST), POST fields, headers, a
  cookie string, and an optional "testable parameter" to pin sqlmap to
  one specific field instead of trying all of them.
- **Detection** -- test level (1-5) and risk (1-2 only -- see below),
  which back-end DBMS to assume (or let sqlmap detect it), which
  injection techniques to try (boolean-blind, error-based, UNION,
  stacked queries, time-blind, inline), tamper scripts to dodge a WAF/filter,
  and the usual `--random-agent` / `--fingerprint` / `--exclude-sysdbs`
  toggles plus thread count and request delay.
- **Enumerate** -- what to pull once sqlmap confirms an injection point:
  banner, current user/db/hostname, DBA check, list databases/tables/columns,
  full schema, row counts, or dump table data. Leave everything unticked
  to just confirm the injection with nothing enumerated. Actions that
  need a specific table scope it progressively -- a column needs a
  table, a table needs a database -- or search by name instead if you
  don't already know the exact one. Dumping supports a row range so a
  big table doesn't mean an unbounded pull.

**Risk level 3 isn't offered -- not blocked after the fact, never shown
as an option at all.** sqlmap's own documentation describes risk 3's
OR-based payloads as able to modify every row of a table; everything
else risk 1-2 cover (the actual SQLi detection and read-only
enumeration this module exists for) doesn't carry that same "a false
positive rewrites your data" risk. **Likewise, nothing here reaches the
operating system, the filesystem, the Windows registry, or an
interactive/raw-SQL shell** -- no `--os-shell`, `--os-pwn`, `--file-read`,
`--file-write`, `--reg-read`, `--sql-shell`, or anything in that family
has a field, a flag, or a code path in October at all. This is the exact
same line October Exploit already draws around Metasploit, applied to
sqlmap: find and report what's there, don't turn that into a shell on
the box.

Same live Server-Sent-Events feed as Enumeration, and the same flat
in-page findings instead of an HTML/PDF report -- an injection point,
a confirmed technique and payload, and whatever you asked it to
enumerate, structured and rendered as it comes back (including the raw
tool output above it, for anyone who wants to read sqlmap's own words
directly).

**This still sends real injection payloads at a real target, and
"Dump table data" pulls real rows out of a real database.** Treat it
with the same care the Enumeration section asks for Hydra: this is a
working tool running against whatever you pointed it at, not a
simulation of one.

## October Exploit

**Read-only.** Pick a past Recon scan (or type a product/version by
hand) and see which Metasploit modules match, ranked, with a
`use <module>` line to paste into your own `msfconsole` session.

**There is no RHOST/LHOST/RPORT/LPORT field anywhere, no payload picker,
and no button that launches or configures anything.** An automated
"pick an exploit, set a target, fire" panel is a weaponization control
panel whatever the framing (CTF, authorized pentest, or otherwise), and
isn't what this is. What you get is exactly what Metasploit's own
`search` command would show you, minus a few seconds of typing and
minus needing to remember the module's exact path.

Mechanically, it never shells out to `msfconsole` at all (which takes
several seconds just to start). It reads Metasploit's own module
metadata cache straight off disk --
`/usr/share/metasploit-framework/db/modules_metadata_base.json` on a
standard Kali/apt install, with a Rapid7-omnibus-installer path also
checked -- and matches it against the product/version string in Python.
If neither guessed path is right for your install, point October at the
real one:

```bash
export OCTOBER_MSF_CACHE_PATH=/path/to/modules_metadata_base.json
```

The page says plainly when the cache wasn't found, rather than quietly
returning zero results forever.

**Click any match to open "View all options & targets."** That expands
to the module's full, real option surface -- not just RHOSTS/RPORT, but
everything it declares (`SMBUser`, `VERIFY_TARGET`, `ProcessName`,
whatever's actually there), each one's required/optional state, default
and description; every target it supports; its CVE/EDB/vendor
references (CVE and EDB ones link straight to NVD/Exploit-DB); and a
ready `use` / `set RHOSTS` / `set RPORT` / `show options` block, pre-filled
with the real host and port when you got there from a Recon report, to
paste into your own `msfconsole`. This also never shells out to
anything -- the extra detail beyond the module cache (the full option
list) comes from reading the module's own `.rb` source file off disk
directly (see `core/msf_module_info.py`), a plain-text read, not a Ruby
interpreter, so a module with an unusual coding style degrades to "this
much could be read" rather than guessing. **This still never adds an
RHOST/LHOST field or a launch button of any kind** -- more to look at,
nothing new that runs.

## October Cracker

A CyberChef-style toolbox for the small jobs that come up mid-engagement:
what does this hash match, what's this blob actually encoded as, what
does a captured JWT actually say. Unlike every other module, Cracker
doesn't shell out to anything -- **it runs entirely as JavaScript in
your own browser.** Nothing you paste, type or drop into this page is
sent to `app.py` or anywhere else; there's no route, no request, no
report, no history.
That's a deliberate architecture choice, not a smaller version of the
same pattern as the other modules:

- Hashing and encoding are fully-specified, version-stable algorithms.
  There's no CLI-flag drift to curate here the way there is for, say,
  theHarvester or Hydra, so there's nothing gained by shelling out to
  `md5sum`/`base64`/`xxd` instead of just computing the same
  well-defined output directly.
- Keeping it client-side means a secret you're decoding (a captured
  token, a cookie, a password hash) never leaves your machine -- not
  even to the Flask process on the same box.
- It also means Cracker works from a saved copy of this page with no
  server running at all, same spirit as the Recon report being
  self-contained.

**Hash** computes MD5, SHA-1, SHA-256, SHA-384, SHA-512 and CRC32 all at
once, live as you type, for pasted text or a dropped/browsed file.
MD5 and CRC32 are hand-rolled JavaScript (RFC 1321 and the standard
CRC-32/ISO-HDLC table, respectively -- both cross-checked against
Node's own `crypto`/`zlib` during development, not just against hand-
picked test strings); SHA-1/256/384/512 run through the browser's own
Web Crypto (`crypto.subtle.digest`), not a reimplementation. Each digest
has its own copy button.

**Encode/Decode** covers Base64 (standard and URL-safe), Base32 (RFC
4648 §6), Hex, Binary, URL encoding, HTML entities, and Ascii85 --
every one bidirectional, with a "Use as input" button for chaining
(decode once, then again, to peel multiple layers). A few scope notes,
stated in the page itself, not just here: HTML entity decode
understands the 5 XSS-relevant named entities plus numeric entities
(`&#39;` / `&#x27;`), not the full HTML5 named-entity table (no
`&nbsp;`, `&copy;`, etc.); Ascii85 is the Adobe/PDF-style variant
(`'!'`-`'u'`, with the `z`-for-all-zero shortcut accepted on decode),
not Z85 or RFC 1924 -- there are several incompatible things called
"Base85" and this page is specific about which one it speaks. Invalid
input (odd-length hex, a bad Base64 character, a malformed
percent-escape) shows a plain-English error instead of silently
producing garbage.

**Ciphers** covers Caesar/ROT-N (plus a "try all 26 shifts" brute-force
table, since there are few enough that showing every one is cheap and
useful when the shift itself is unknown), Atbash (a fixed mirror
substitution -- no key, so Encode and Decode do the same thing),
Vigen&egrave;re, a keyword-driven Substitution cipher, and Rail Fence. As
with Encode/Decode, only letters are transformed -- digits, spaces and
punctuation always pass through unchanged, and case is kept per
character, independent of the shift/key. Two scope notes worth stating
plainly: Vigen&egrave;re's keyword position only advances on letters in
the input text (so punctuation in the middle of a sentence doesn't throw
off the key cycle), and Substitution builds its cipher alphabet from a
keyword -- the keyword's own unique letters, then whatever's left of
A-Z in order -- rather than asking you to type out a raw 26-letter
permutation by hand.

**Keys & Tokens** covers four related jobs. A **random token/password
generator** with independent lower/upper/digit/symbol toggles and a
length slider, built on `crypto.getRandomValues()` with rejection
sampling to pick an unbiased character index (never `Math.random()` --
this is explicitly a security tool, so the randomness has to actually
be the kind that matters for a password or a secret). A **UUID v4
generator** (`crypto.randomUUID()` where the browser has it, a
spec-correct manual fallback where it doesn't -- v4 only, no v1/v3/v5).
An **HMAC calculator** over SHA-1/256/384/512 via Web Crypto, with the
key and message each independently toggleable between UTF-8 text and
hex bytes. And a **JWT decoder/verifier/signer**: decode shows the
header and payload of any JWT with no key needed (that's just Base64),
verify checks the signature against a secret you supply, and sign
builds a fresh HS256/384/512 token from a header and payload you edit.

JWT support is deliberately HS*-only (HMAC/shared-secret) --
RS256/PS256/ES256 and friends need a real RSA or EC keypair, not a
secret string, so verify reports those as **unsupported, not invalid**.
That distinction is the whole design of the verify result: it's a
three-state outcome (not checked / valid / invalid), never a two-state
one, because collapsing "I didn't check this" into the same bucket as
"I checked this and it's wrong" is exactly the kind of ambiguity that's
dangerous in a tool whose entire job is telling you whether a signature
can be trusted. The UI keeps the same three states visually distinct
(grey/neutral, green, red) rather than defaulting an unchecked token to
looking either safe or broken.

## The theme

**v4, "instrument console."** Same floating-terminal-window identity as
before (the window-bar's traffic-light dots double as the module nav,
the footer statusbar reads like a tmux/vim status line) built out of
three distinct materials instead of one flat background: brushed metal
for the chrome (title bar, status line), glass for every content panel
and card (translucent, blurred, catching a highlight along its top
edge, because it's a pane sitting a few millimetres above the console
behind it), and solid/opaque for anything that has to stay perfectly
legible -- console output, code blocks, tables, form inputs.

Two accents, two jobs, never swapped: **brass** is identity -- what you
can click, the option you picked, the page you're on, focus rings,
links. **Signal** (a desaturated phosphor green, closer to an old radar
scope than a brand swatch) is state -- what the system is doing right
now: a running scan, a live terminal cursor, literal command syntax.
Two typefaces the same way: IBM Plex Serif for anything a person wrote
(page titles, panel headings), IBM Plex Mono for anything a tool
produced (flags, console output, option tables, status text).

Motion stays deliberate, on purpose: a radar sweep tied to real log
lines while a scan runs, and a brief flourish on a genuinely big moment
(a credential found, a critical finding, a sealed report) -- never on
routine success, so it still means something when it fires. Everything
else is answer-to-action motion only (hover, focus, open, submit). The
home page's typed `$ october --help` boot sequence is the one exception
kept from v3 -- the full text is always present in the DOM for
no-JS/reduced-motion/screen readers; JS re-types it for everyone else.

## Exploit lookup, not exploitation

A reasonable question: why no `msfvenom`, and why does Exploit only
*show* modules instead of running them?

`msfvenom` is a payload *generator/encoder* for something you deliver to
an already-chosen exploit -- it doesn't search for vulnerabilities, so it
was never the right tool for "what's exploitable here." What actually
answers that, with nothing beyond what Kali already ships:

- **`searchsploit`** (October Recon, automatic) -- local Exploit-DB
  mirror, by product/version string.
- **Metasploit's own module index** (October Exploit, manual trigger) --
  the same data `msfconsole`'s `search` uses, read straight from its
  cache file.

Both stop at "here's what exists and here's the reference you'd need."
Actually configuring and firing an exploit is a different, much more
consequential kind of tool than a recon/lookup suite, and deliberately
isn't part of October -- open `msfconsole` yourself for that part.

## Setup

```bash
git clone <this project, however you got it>
cd october
chmod +x setup.sh
./setup.sh
```

`setup.sh` installs `nmap`, `curl`, `whois`, `theharvester`, `gobuster`, `nikto`, `sslyze`,
`ffuf`, `hydra`, `sqlmap`, `exploitdb` (for `searchsploit`), `metasploit-framework`
(for October Exploit -- usually already on Kali, installed here too for a
non-Kali Debian-based box) and a wordlist package via `apt`, then sets up
a Python venv and installs Flask.

**Optional, recommended:** let nmap run SYN scans / OS detection without
running the whole app as root:

```bash
sudo setcap cap_net_raw,cap_net_admin,cap_net_bind_service+eip $(which nmap)
```

Without this, leave Nmap's Port Scanning technique on **Auto** (the
default) -- it quietly falls back to a Connect scan instead of erroring
out.

**Optional:** the Export PDF button needs Chromium or Chrome on `PATH`:

```bash
sudo apt install chromium
```

`setup.sh` doesn't install it for you -- it's a large package and only
this one button uses it. It checks for one and tells you; until there is
one, the button stays disabled (and `Ctrl+P` on the report still works in
any browser).

## Running it

```bash
source .venv/bin/activate
python app.py
```

Open **http://127.0.0.1:7331**. The app binds to `127.0.0.1` only, on
purpose -- it's a local tool that runs real scans with real system
capabilities, it should not be exposed to a network (see `config.py` if
you understand the implications and want to change this).

The Tools step shows which binaries it found; a tool that isn't on PATH
is disabled there with an install hint rather than letting a scan start
and lose a stage silently.

## Project layout

```
october/
├── app.py                     Flask routes: /, /recon, /enumeration, /web, /exploit,
│                               /cracker, /api/*, SSE streams (Recon + Enumeration +
│                               Web), report files
├── config.py                  Paths, timeouts, the TOOL_BINARIES list
├── setup.sh                   Kali/Debian package + venv setup
├── requirements.txt
├── core/
│   ├── option_catalog.py      Single source of truth: every Recon/Enumeration/Web
│   │                           flag, label and tooltip/reason (drives /api/options;
│   │                           UI copy and the actual command can never drift)
│   ├── validators.py          Target + option validation -- everything is checked
│   │                           against option_catalog's allow-lists before it
│   │                           reaches an argv list (never shell=True, anywhere)
│   ├── process_utils.py       Shared subprocess runner, line-by-line streaming
│   ├── errors.py              ValidationError
│   ├── netutil.py             Web-port heuristics, http/https detection, address classification
│   ├── toolcheck.py           Detects installed tools + available wordlists
│   ├── nmap_scanner.py        Builds nmap argv; discovery / portscan / quick modes
│   ├── curl_recon.py          GET/HEAD banner grab (status, headers, title)
│   ├── http_status.py         Plain-English meaning for each HTTP status code
│   ├── gobuster_scanner.py    Builds gobuster argv; TLS + wildcard-abort fixes
│   ├── nikto_scanner.py       Builds nikto argv (-ask no -nointeractive always
│   │                           on); parses its own -Format json output file
│   ├── sslyze_scanner.py      Builds sslyze argv; runs only on ports detect_scheme()
│   │                           already confirmed speak TLS; parses sslyze's own
│   │                           --json_out file against its official schema
│   ├── whois_recon.py         Classic whois + RDAP, side by side
│   ├── theharvester_scanner.py Builds theHarvester argv from only the flags
│   │                           confirmed stable across its own version history;
│   │                           parses its live stdout, not a saved file (see
│   │                           Design notes below); runs once per scan, not
│   │                           per host -- it's OSINT by domain, not by IP
│   ├── vuln_search.py         searchsploit lookups (automatic, version-driven)
│   ├── ffuf_scanner.py        Builds ffuf argv (randomized per-run FUZZ keywords);
│   │                           parses its own JSON output file
│   ├── hydra_scanner.py       Builds hydra argv; parses live stdout only -- -o/-b
│   │                           would silence the one line that matters (see Design
│   │                           notes below)
│   ├── wordlists.py           System + uploaded wordlists, ID-based resolution
│   │                           (the browser never sends a filesystem path)
│   ├── sqlmap_scanner.py      Builds sqlmap argv; parses its box-drawn tables
│   │                           (--dbs/--tables/--columns/--dump) with a
│   │                           count-driven reader, not a fixed border count
│   │                           (see Design notes below)
│   ├── scan_orchestrator.py   Runs the Recon pipeline in a background thread,
│   │                           one SSE event per line of tool output
│   ├── enum_orchestrator.py   Same pattern for Enumeration: single target:port,
│   │                           runs ffuf and/or hydra, no report generation
│   ├── web_orchestrator.py    Same pattern again for Web: single target:port,
│   │                           runs sqlmap, no report generation
│   ├── report_generator.py    Risk score + renders the Recon report; also the
│   │                           reports/raw/*.json listing Exploit's, Enumeration's
│   │                           and Web's target pickers all read from
│   ├── pdf_export.py          Report -> PDF via a real headless Chromium/Chrome
│   │                           (argv-only, timeout-bounded, temp files cleaned up)
│   ├── msf_search.py          October Exploit: reads Metasploit's module-cache
│   │                           JSON straight off disk, matches + ranks. No
│   │                           subprocess, no msfconsole, nothing launched.
│   └── msf_module_info.py     The "View all options & targets" panel: resolves
│                               a module's own .rb file from the cache's "path"
│                               field and best-effort parses register_options /
│                               register_advanced_options. Still no subprocess --
│                               a plain-text read, never a Ruby interpreter.
├── templates/
│   ├── home.html               Landing page -- philosophy + module cards
│   ├── recon.html              Recon wizard shell
│   ├── enumeration.html        Enumeration wizard shell
│   ├── web.html                Web wizard shell
│   ├── exploit.html            Exploit page shell
│   ├── cracker.html            Cracker page shell (Hash / Encode-Decode /
│   │                             Ciphers / Keys & Tokens tabs -- all four built)
│   └── report_template.html    Self-contained report (own inline CSS + print theme)
├── static/
│   ├── css/style.css           Theme v4 ("instrument console") tokens + full component library
│   └── js/
│       ├── fx.js               Radar sweep + matrix/stamp flourish, shared by both wizards
│       ├── main.js             Recon wizard state machine + SSE handling
│       ├── enum.js             Enumeration wizard state machine + SSE handling
│       ├── web.js              Web wizard state machine + SSE handling
│       ├── exploit.js          Exploit page: report picker, manual search, results,
│       │                         per-module options/targets/references detail panel
│       └── cracker.js          Cracker page: hashing, encode/decode, ciphers,
│                                 keys & tokens -- all pure functions + DOM wiring,
│                                 nothing touches the network (see its own module
│                                 docstring; also runnable under Node for unit
│                                 testing -- see Design notes below)
├── uploads/wordlists/           Gobuster/ffuf/Hydra wordlists uploaded through either wizard
└── reports/
    ├── *.html                   Generated Recon reports
    └── raw/*.json               Raw findings JSON, one per Recon scan
```

## Design notes / why it's built this way

- **No `shell=True`, anywhere, and no free-text reaches argv unchecked.**
  Every external command is built as an argument list. The target field
  accepts an IP/CIDR/range only through an anchored regex (a value
  starting with `-` is structurally impossible to submit -- nmap and
  gobuster parse their own argv and would otherwise treat a leading dash
  as a flag no matter where it sits in the list). Every Recon option is
  a fixed key checked against `core/option_catalog.py` -- the UI can
  show whatever rich choices it wants, but only a catalog key, never a
  raw flag string, ever reaches a subprocess call.
- **October Exploit has no subprocess at all.** It reads a JSON file and
  matches strings in Python -- there's no argv to build and nothing to
  allow-list, which is a meaningfully smaller attack surface than the
  rest of the app, not just a policy choice layered on top of one. The
  per-module detail panel extends this the same way: a module's real
  option list comes from reading its own `.rb` file as plain text (a
  bracket- and string-aware splitter, not a Ruby interpreter), never
  from `msfconsole`. The only thing from the HTTP request involved in
  finding that file is the module's `fullname`, and it's used purely as
  a dict lookup against Metasploit's own cache -- never concatenated
  into a path or a command -- so it's checked against that cache's real
  keys before anything resolves to a file at all.
- **Each Recon stage is isolated and fault-tolerant.** If `gobuster`
  isn't installed, or `searchsploit` times out, or a host has zero open
  ports, that stage logs it and the pipeline keeps going.
- **Live feed is real tool output**, not a progress bar -- SSE streams
  each line as the subprocess prints it.
- **Raw JSON findings are saved separately from the HTML report**, fully
  structured -- October Exploit's report picker already depends on this;
  a future "summarize this scan" step would too.
- **PDF export drives a real browser instead of adding a PDF library.**
  A headless Chromium/Chrome prints exactly what `Ctrl+P` would, from the
  same stylesheet -- no second rendering engine to keep in sync with the
  report's CSS, and no new Python dependency. It follows the same rules
  as every other subprocess here: argv list only, a timeout, nothing
  user-supplied on the command line (the only input is a report October
  wrote itself).
- **ffuf's FUZZ keyword is randomized per run, not the literal word
  "FUZZ."** ffuf substitutes its keyword wherever it appears anywhere in
  the whole constructed request -- not just the one position you marked
  to fuzz. If a literal, non-fuzzed field happened to contain the text
  "FUZZ" too, ffuf would substitute inside it by accident. Rather than
  scanning every literal value to forbid that text, each run gets its
  own random suffix (`OCTFUZZ1_<8 hex chars>`, `OCTFUZZ2_<...>`, ...)
  generated fresh per scan, so an accidental collision isn't realistically
  possible. The path field is the one place you still type the literal
  word `FUZZ` yourself -- October rewrites that one occurrence to the
  real keyword before building argv.
- **Hydra's output is parsed from live stdout only -- no `-o`/`-b` file,
  ever.** The obvious design would mirror ffuf (write a structured output
  file, parse it after). Two independent hydra manpage mirrors say, word
  for word: `-o FILE` writes found credentials "to FILE instead of
  stdout" -- not in addition to it. Passing `-o` wouldn't add a second
  copy of the result; it would silence the one stdout line October's live
  view actually needs. So hydra_scanner.py parses hydra's own live
  output instead (same discipline as every other October scanner: never
  scrape colored terminal text, never guess an unconfirmed schema),
  which also sidesteps `-b json`'s schema -- something this project's own
  research could never independently confirm to the standard the rest of
  it holds to.
- **Nikto always runs with `-ask no -nointeractive`, not as a user
  option.** Nikto's own `-ask` flag defaults to "yes" (asking whether to
  submit an update) -- a real blocking prompt risk for a subprocess with
  nothing attached to answer it. `-nointeractive` is the comprehensive
  version of the same safety flag. Both are sent unconditionally, the
  same role `--batch` plays for sqlmap below. Nikto's separate
  keypress-driven status/pause feature (space for status, `p` to pause)
  was checked against Nikto's own documentation and confirmed to be
  non-blocking polling, not a hang risk -- so it needed no flag at all.
- **Nikto's `-Format json` schema is sourced from a real parser written
  against Nikto's actual output, not from Nikto's own source.** Nikto's
  JSON writer lives in its Perl source, which this project's own
  research couldn't fetch cleanly to confirm directly -- so
  `nikto_scanner.py` says so in a comment, and parses defensively
  (missing file, malformed JSON, or an unexpected shape all come back as
  "no findings," never a crash) rather than assuming every field it
  expects is always present.
- **SSLyze's JSON schema is sourced from its own official schema file,
  not a third party's.** Unlike Nikto above, sslyze's GitHub repo ships
  a real `json_output_schema.json` -- fetched directly and cross-checked
  against two independent real-world parsers (secureCodeBox's and 18F's)
  before `sslyze_scanner.py` was written against it. One field group
  still isn't to that standard: a certificate's own subject, issuer,
  validity dates and key size. Every source found for those was either
  an older sslyze generation's Python-API attribute names, not its
  current JSON field names, or unreachable. Per this project's own
  rule -- measured, not assumed -- that module simply doesn't parse or
  display them, and says so in its own docstring and in the report,
  rather than guessing at a shape that was never confirmed.
- **SSLyze's Standard/Focused split exists to sidestep an unconfirmed
  CLI question, not to add a feature for its own sake.** Nothing found
  in sslyze's own documentation says whether naming one individual check
  flag (`--heartbleed`, say) *restricts* the scan to only that check, or
  *adds* it on top of the default battery. Standard mode never touches
  those flags at all, so it matches sslyze's documented default
  regardless of which the real answer is; Focused mode is labeled as
  running "only the checks ticked below," which is true either way. The
  Review step warns if Focused is picked with nothing ticked, since an
  empty Focused selection would quietly run sslyze's bare default
  invocation -- not an error, just worth flagging before it surprises
  anyone.
- **SSLyze only ever runs on a port `detect_scheme()` already confirmed
  speaks TLS.** It reuses the exact same real-handshake probe every
  other per-port tool here already makes in the same loop iteration,
  rather than guessing from a port number or trying every web port and
  reporting sslyze's own connection failure as a finding. A plain-HTTP
  port gets one clear log line explaining it was skipped, not a wasted
  attempt or a confusing empty result.
- **theHarvester's flags were curated against a real, confirmed
  version-drift problem, not assumed.** An older, widely-copied cheat
  sheet's `-r`/`-t`/`-v`/`-g` don't mean what they mean in theHarvester's
  current GitHub README (`-r` was `--take-over`, is now
  `--dns-resolve`; `-t` was `--dns-tld`, is now `--take-over`), and Kali
  packages 4.8.2 while upstream has since shipped 4.10.x and 4.11.x --
  confirmed directly against Kali's own `kali.org/tools/theharvester`
  page and theHarvester's GitHub tags, not inferred from either side
  alone. Rather than target whichever interface happens to be newest,
  or guess which meaning applies to whatever's actually installed,
  `option_catalog.py`/`theharvester_scanner.py` use only the flags
  confirmed to mean the same thing on both sides of that gap: `-d`,
  `-b`, `-l`, `-n`, `-c`, `-e`. Every other single-letter flag is left
  out entirely.
- **theHarvester's output is parsed from live stdout, not a saved file
  -- the same reasoning as Hydra above.** The obvious design would pass
  `-f <path>` and parse a structured output file afterwards, the way
  `ffuf_scanner.py`/`sqlmap_scanner.py` do. That file's internal
  structure is exactly the part that's genuinely version-dependent here
  (new fields, renamed keys, different nesting across 4.8 vs 4.10 vs
  4.11) -- parsing it would mean guessing a schema this project's
  research could never pin to one version. theHarvester's own stdout
  convention, by contrast, is confirmed verbatim from real captured
  runs (two independent write-ups): `[*] <Category> found: <N>`, a
  dashed separator, then one item per line; or `[*] No <category>
  found.` with nothing following. `theharvester_scanner.py` parses
  exactly that, and keeps each item line verbatim (the Hosts category
  in particular prints `hostname:ip` pairs on one line) rather than
  guessing at a delimiter that wasn't confirmed to the same standard as
  the header-line convention itself.
- **The 12-source list is a deliberately small, confidently-describable
  subset of the ~50 theHarvester now ships, not an attempt at
  completeness.** Each one was checked directly against theHarvester's
  own current `--source` option list and picked for needing no API key
  and being easy to describe honestly in one line; a long tail of
  sources this project couldn't confidently characterize was left out
  rather than listed with a guessed description. Separately, the binary
  itself is looked up under both `theHarvester` and `theharvester` --
  every source documents the mixed-case spelling, but Debian/Kali
  packaging conventions sometimes lowercase a binary name regardless of
  how upstream spells it, and this project had no way to confirm which
  one a given install would use.
- **October Web skips the Tools step Recon and Enumeration both open
  with.** That step exists to let a run skip tools you don't want or
  don't have -- real signal when there are 2-4 of them. Web only ever
  runs one tool, so a lone mandatory checkbox in front of it would be a
  click that changes nothing; the wizard goes straight to Target instead.
- **sqlmap's `--dbs`/`--tables`/`--columns`/`--dump` output is parsed by
  counting declared rows, not by counting box-drawing borders.**
  `--tables` prints one ASCII box per database (top/bottom border, no
  header row), but `--columns` and `--dump` print a *third* border after
  their header row -- a fixed "two borders closes the box" rule
  silently truncates those to just the header. `sqlmap_scanner.py`
  instead reads the row count sqlmap itself declares (`available
  databases [3]:`, `[3 columns]`, `[2 entries]`) and only closes a box
  once that many real rows have been collected, so an interior border is
  correctly read as "the header just ended," not "the table just ended."
- **Risk level 3 has no field anywhere in the catalog, the validator, or
  the UI -- not a value the UI hides, one that doesn't exist to hide.**
  Same reasoning as October Exploit's missing RHOST field: a structural
  absence can't be reached by a crafted request the way a server-side
  "if risk == 3: reject" check could be bypassed by one that skips the
  UI entirely. The OS/filesystem/registry/raw-SQL-shell family of flags
  (`--os-shell`, `--os-pwn`, `--file-read`, `--file-write`, `--reg-read`,
  `--sql-shell`, and the rest) gets the same treatment.
- **The 10-thread cap on sqlmap's `--threads` is October's own
  conservative choice, not a claimed sqlmap limit.** Unlike Hydra's
  `-o`/`-b` behavior above (independently confirmed against two manpage
  mirrors), nothing in sqlmap's own documentation was found specifying a
  maximum thread count -- so rather than guess at one and attribute it to
  sqlmap, `option_catalog.py` caps it at 10 and says so in a comment,
  plainly as October's own default, not sqlmap's.
- **Cracker's algorithms are tested against known answers before they
  ever reach a text box, not just eyeballed.** MD5 and SHA-1/256/384/512
  were cross-checked against Node's own `crypto` module and CRC32
  against Node's `zlib.crc32` for a range of inputs, plus the canonical
  RFC 1321 (`md5("abc")`) and CRC-32/ISO-HDLC check values; Base64 and
  Base32 round-trip and encode exactly to RFC 4648's own Appendix B/C
  test vectors (`"foobar"` -> `MZXW6YTBOI======`, etc.); Ascii85 matches
  Adobe's own canonical `"Man "` -> `9jqo^` example. `cracker.js` ends
  with a `module.exports` guard that's inert in a real browser
  (`typeof module` is `"undefined"` there) but lets the exact shipped
  file be loaded and exercised under Node during development -- so
  there's one source of truth, never a "tested" copy that can drift
  from the "shipped" one.
- **Why Ascii85 specifically, and why that exact alphabet.** "Base85"
  names at least three incompatible alphabets in common use (Adobe/PDF
  Ascii85, Z85, RFC 1924). Rather than pick one and call it "Base85"
  unqualified, the page and this README both say precisely which:
  Adobe-style, `'!'`(33)-`'u'`(117), the `z` shortcut accepted on decode
  but never produced on encode (predictability over a marginally smaller
  output). Same instinct as being precise about which SSLyze/theHarvester
  fields aren't captured, above -- state the exact scope instead of
  letting "Base85" quietly stand in for whichever variant was easiest.
- **HTML entity decode uses a small hand-written table (the 5 XSS-
  relevant named entities, plus generic numeric `&#39;`/`&#x27;`
  decoding), not the full HTML5 named-entity list (`&nbsp;`, `&copy;`,
  hundreds more).** A real browser `<textarea>`-based decode trick would
  cover all of those for free, but would also pull in a DOM dependency
  for something that's otherwise plain string logic testable under
  Node (previous bullet) -- scope was kept deliberately narrow and
  stated plainly in the page instead.
- **Caesar gets a brute-force table; Vigen&egrave;re doesn't, and that's a
  line drawn on purpose.** There are only 26 possible Caesar shifts, so
  showing every single one is cheap and lets you eyeball which row
  reads as English. Recovering an unknown Vigen&egrave;re key is a
  genuinely different kind of problem -- real cryptanalysis (Kasiski
  examination, frequency analysis), not a 26-row enumeration -- and
  building that is out of scope for what this page is: encode/decode
  utilities for a key or shift you already have, not a codebreaking
  tool. Same reasoning either way: do the cheap, complete thing when
  it's actually cheap and complete, say plainly when something further
  would be a different project instead of quietly shipping a partial
  version of it.
- **Random token/password generation uses `crypto.getRandomValues()`,
  never `Math.random()` -- deliberately, since this is a security tool
  and `Math.random()` isn't a cryptographic primitive.** Turning random
  bytes into an unbiased pick from an arbitrary-size character set isn't
  just "mod the byte," either -- that biases toward the low end of the
  set whenever its size doesn't evenly divide 256. `secureRandomInt`
  uses rejection sampling instead: it works out the largest multiple of
  the set's size that still fits the byte range it draws from, and
  re-draws on the rare value that falls outside that range, so every
  character stays exactly as likely as every other one.
- **UUID generation is v4 only, on purpose.** `crypto.randomUUID()` is
  used directly wherever the browser provides it, with a spec-correct
  manual fallback (version nibble set to 4, variant nibble set to 8-b,
  everything else from `crypto.getRandomValues()`) where it doesn't.
  v1 (time-based) and v3/v5 (namespace+name hash-based) identify
  something different and solve a different problem -- not built here.
- **JWT verification is a three-state result -- not checked / valid /
  invalid -- never a two-state one, and the page keeps those three
  states visually distinct (grey, green, red).** Folding "no secret was
  given" or "this token uses an algorithm we can't check" into the same
  result as "checked, and it's wrong" would be a dangerous ambiguity in
  a tool whose whole job here is saying whether a signature can be
  trusted -- an empty secret field must never render as either safe or
  broken. The same reasoning sets the scope: verify and sign cover only
  the HS256/384/512 (HMAC, shared-secret) family; an RS256/PS256/ES256
  token still decodes fine (that part needs no key at all) but reports
  as **unsupported**, never as invalid, since actually checking it needs
  a real RSA or EC public key, not a secret string.
- **HMAC and JWT got the same testing discipline as Hash and
  Encode/Decode.** Every HMAC digest (SHA-1/256/384/512, with the key or
  message independently toggled between UTF-8 text and hex bytes) is
  cross-checked against Node's own `crypto.createHmac`; the JWT tests
  build a token independently with Node's `crypto` and confirm
  `cracker.js` decodes and verifies it correctly, then run the same
  check in reverse -- sign a token in the page itself and confirm an
  independently-computed HMAC matches its signature byte-for-byte.

## Roadmap

- **AI/chatbot summary step** -- feed `reports/raw/<scan_id>.json` to an
  LLM for a plain-English "here's what's exploitable and how" writeup.
  The JSON is already shaped for this.
- **John the Ripper** -- needs a hash source first (a credential dump
  gobuster/nmap turns up, or an authenticated post-exploitation step);
  nothing in the current pipeline produces hashes yet. October Cracker
  (above) may end up covering the offline-hash-cracking need directly.
- Full nmap octet-range syntax beyond CIDR/last-octet, hostname targets.

## Troubleshooting

- **A tool shows disabled on the Tools step** -- re-run `./setup.sh`, or
  install it directly (`sudo apt install nmap curl whois theharvester
  gobuster nikto sslyze ffuf hydra exploitdb metasploit-framework sqlmap`).
- **No wordlists found** -- `sudo apt install dirb` (installs
  `/usr/share/wordlists/dirb/*.txt`), or upload one through the Gobuster
  step directly.
- **Gobuster finds nothing, or exits with an error** -- check the live
  feed during the scan: it surfaces gobuster's own reason (wildcard
  response, TLS error, connection refused, no route to host, DNS
  failure, timeout, a bad or missing wordlist, permission denied) instead
  of a silent empty result, and every failure message -- including the
  generic fallback for anything not specifically recognized -- now
  echoes gobuster's own last few output lines verbatim, so the exact
  wording is always visible even when October can't classify it further.
  A missing/moved wordlist is caught before gobuster even runs, with its
  own clear message. Results are never filtered by status code, so an
  empty result on its own means gobuster itself came back empty, not
  that October hid something. If you hit an error the live log doesn't
  explain, that's worth reporting with the exact text gobuster printed.
- **Nikto shows disabled on the Tools step, or a banner says the tool is
  missing** -- `sudo apt install nikto` (already included in
  `./setup.sh`), then reload the page.
- **Nikto's findings have no severity color or badge, just a numeric
  ID** -- that's intentional, not missing styling -- see Design notes
  above for why.
- **SSLyze shows disabled on the Tools step, or a banner says the tool
  is missing** -- `sudo apt install sslyze` (already included in
  `./setup.sh`; it's also on PyPI as `pip install --break-system-packages
  sslyze` if your distro doesn't package it), then reload the page.
- **SSLyze didn't run on a port you know serves TLS** -- it only runs
  where October's own TLS probe (the same one curl/gobuster/nikto use
  to pick a scheme) already confirmed a handshake; check the live feed
  for that port's line. A port that's actually plain HTTP, or that
  refused the connection outright, is correctly skipped, not a bug.
- **SSLyze's report has no certificate subject, issuer, validity dates
  or key size** -- intentional, not a parsing failure: see Design notes
  above for why those specific fields aren't parsed. This app doesn't
  capture those fields anywhere, including the downloadable raw JSON --
  run sslyze yourself against the target if you need the full
  certificate chain.
- **theHarvester shows disabled on the Tools step, or a banner says the
  tool is missing** -- `sudo apt install theharvester` (already included
  in `./setup.sh`), then reload the page. If it's installed but still
  shows disabled, check which binary name it installed under --
  `theHarvester` and `theharvester` are both tried, but a third variant
  wouldn't be found.
- **theHarvester's step won't let you continue** -- it needs a domain
  (not the IP target above -- see *October Recon* above for why) and at
  least one source ticked; the Review step also warns if either is
  still missing when you reach it.
- **theHarvester's report shows no categories, or a warning instead of
  results** -- check the live feed during the scan for its actual
  output: a public source can rate-limit, time out, or simply have
  nothing on a given domain, and theHarvester says so in its own stdout
  rather than October inventing a reason. A warning naming a specific
  exit code or "nothing recognized" means theHarvester ran but didn't
  print anything this module's parser could match -- the raw log above
  the warning has its exact wording.
- **nmap errors out immediately in Port Scanning mode** -- you likely
  picked SYN, UDP or Aggressive explicitly without root/setcap. Use the
  **Auto** technique (the default), or grant the capability -- see
  Setup above.
- **A CIDR/range is rejected** -- it's capped at /24 (256 addresses) to
  keep scan time and blast radius sane. Scan a narrower slice.
- **Enumeration's "pick a port from a past Recon scan" list is empty** --
  it only offers scans that are actually on disk in `reports/raw/`. Run a
  Recon scan first, or enter the target and port by hand below it.
- **ffuf's step says the path must contain FUZZ** -- that's ffuf's own
  requirement whenever "Fuzz this" is on for the path, not just
  October's: the path needs the literal word `FUZZ` exactly once (e.g.
  `/admin/FUZZ` or `/FUZZ.php`). Turn "Fuzz this" off for the path if you
  only meant to fuzz a POST field or header instead.
- **Hydra's step won't let you continue** -- it needs at least one of
  username/password marked "Fuzz this" with a wordlist picked. For
  `http-post-form`/`https-post-form`, it also needs exactly one form
  field marked role "username" and one marked "password," plus a
  condition (text that shows up on a failed or successful login) --
  Hydra can't tell a login worked without one.
- **Web's "pick a port from a past Recon scan" list is empty** -- same
  cause and fix as Enumeration above: it only offers scans on disk in
  `reports/raw/`. Run a Recon scan first, or enter the target and port
  by hand.
- **Web shows sqlmap disabled, or a banner saying the tool is missing**
  -- `sudo apt install sqlmap` (already included in `./setup.sh`), then
  reload the page.
- **Web's Enumerate step won't let you continue** -- "List columns" and
  "Dump table data" both need a table, and a table needs a database;
  fill in Database/Table (or turn on "Search for a name instead" and
  give it a search term) before moving on.
- **There's no Risk 3 option in Web's Detection step** -- that's by
  design, not a bug or a missing tool -- see *October Web* above for why.
- **October Exploit says Metasploit's module cache wasn't found** -- set
  `OCTOBER_MSF_CACHE_PATH` to the real path of
  `modules_metadata_base.json` on your install (see *October Exploit*
  above).
- **A module's detail panel says it couldn't find/read/parse the source
  file** -- the name, description, targets and references above that
  note still come straight from Metasploit's own cache either way, so
  they're unaffected. The note means either the module's `.rb` file
  wasn't where the cache said it'd be (an unusual install layout), or
  it was read but didn't use a recognizable `register_options([...])`
  shape. Both are expected to happen occasionally across thousands of
  modules written over 15+ years of changing conventions, and October
  says so rather than showing a guessed option list.
- **Export PDF is greyed out** -- no Chromium/Chrome on `PATH`.
  `sudo apt install chromium` (or install Google Chrome), then reload
  the page. It's only offered on the scan you just ran; for an older
  report open its HTML from `reports/` and use `Ctrl+P`.
- **Cracker's SHA-1/256/384/512 rows are blank, or the page's console
  shows `crypto.subtle` is undefined** -- Web Crypto is only available
  in a "secure context" (HTTPS, or `localhost`/`127.0.0.1`). October
  binds to `127.0.0.1` by default, which already satisfies this; it only
  bites if you've reverse-proxied or port-forwarded the app onto a
  plain-HTTP, non-localhost address. MD5 and CRC32 are hand-rolled and
  keep working regardless, since they don't depend on Web Crypto.
- **Cracker's Hash panel says a paste is "too much text to hash live"**
  -- a deliberate cap (5,000,000 characters) so a huge paste can't hang
  the textarea on every keystroke. Use the file option instead (drop the
  same text saved as a `.txt` file); file hashing has no such cap.
- **Cracker's Vigen&egrave;re cipher shows an error about the keyword**
  -- it needs at least one letter A-Z; digits/punctuation-only keywords
  (or an empty one) have nothing to derive a shift from.
- **Cracker's Substitution cipher doesn't ask for a 26-letter
  alphabet** -- that's intentional: type a short keyword (e.g.
  `ZEBRA`) and the page builds the cipher alphabet from it (the
  keyword's unique letters, then the rest of A-Z in order) -- see
  *October Cracker* above. An empty keyword is a valid, if boring,
  input: it degrades to the identity alphabet, so the text comes back
  unchanged.
- **A Cracker copy button doesn't show "Copied", or anything at all** --
  the Clipboard API has the same secure-context requirement as
  `crypto.subtle` above, and can also be blocked by a denied browser
  permission; the button fails silently rather than throwing an error
  over something this minor, so if nothing visibly happens, copy the
  value by hand instead.
- **Keys & Tokens' token generator shows "Pick at least one character
  set"** -- all four toggles (lowercase/uppercase/digits/symbols) are
  off; turn at least one back on.
- **The HMAC tool shows "The key is empty"** -- HMAC always needs a key;
  type one in, or untick "key is hex" if you meant to type it as plain
  text rather than hex bytes.
- **A pasted JWT shows "A JWT has exactly 3 dot-separated parts" or
  "isn't valid Base64url-encoded JSON"** -- the input isn't a complete
  JWT, or got truncated or re-wrapped by whatever you copied it from.
- **JWT verify shows a grey "not checked" result instead of a green or
  red one** -- either no secret has been entered yet, or the token's
  `alg` is outside the HS256/384/512 family this page can check (RS256,
  ES256 and similar need a real RSA/EC key, not a secret string -- see
  *October Cracker* above). Decode still works either way regardless of
  `alg`; only signature verification is affected.
- **Export PDF shows an error under the button** -- the message is the
  browser's own output. If you run October as root, Chromium may refuse
  to start its sandbox; October retries once with `--no-sandbox` for
  exactly that error, but running as a normal user is the better fix.
  Snap-packaged Chromium (Ubuntu's `chromium-browser`) is untested: snap
  confinement can restrict where a browser reads and writes, so if it
  fails there, install the Debian package or Google Chrome's `.deb`, or
  use `Ctrl+P` on the report.
