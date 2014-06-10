## Options

### Global Options
    -f|--format fmt

    File format

    Default Value
    :   None

    json or xml

---

    -h|--http http

    HTTP adapter

    Default Value
    :   net_http_persistent

    httpclient, curb, em_http, net_http_persistent, excon, rack

---

    -j|--json json

    JSON adapter

    Default Value
    :   oj

    oj, yajl, json_gem, json_pure

---


    -o|--out outfile

    Output file

    Default Value
    :   None

    filename.json or filename.xml

---

    -x|--xml xml

    XML adapter

    Default Value
    :   rexml

    ox, libxml, nokogiri, rexml

---

    --[[no-]fo|--](no-)force
    Force overwrite

    Overwrites existing JSON & XML files

---

    --help
    Show this message

---

    -[v|--](no-)verbose
    Prints parameters and options

---

    --version
    Display the program version


### Commands
#### Command: `help  command`
Shows a list of commands or help for one command

Gets help for the application or its commands. Can also list the commands in a
way helpful to creating a bash-style completion function
##### Options
    -c
    List commands one per line, to assist with shell completion


#### Command: `initconfig `
Initialize the config file (~/.lyracyst.yml) using current global options

Initializes a configuration file where you can set default options for command
line flags, both globally and on a per-command basis.  These defaults override
the built-in defaults and allow you to omit commonly-used command line flags
when invoking this program
##### Options
    --[no-]force
    force overwrite of existing config file


#### Command: `look  word`
Fetches word info from Onelook

##### Options
    --[no-]source
    Fetches resource links (verbose)


#### Command: `rb  rhymebrain`
Rhymebrain operations

##### Options
    --lang lang

    ISO639-1 language code (optional). Eg. en, de, es, fr, ru

    Default Value
    :   en

---

    --max max

    (optional) The number of results to return. If you do notinclude this parameter, RhymeBrain will choose how many words to show based on how many good sounding rhymes there are for the word.

    Default Value
    :   None


##### Subcommands
###### Command: `comb  combine`
Fetches combined words (portmanteaus) from Rhymebrain.com

###### Command: `inf  info`
Fetches word info from Rhymebrain.com

###### Command: `rhy  rhyme`
Fetches rhymes from Rhymebrain.com

#### Command: `urb  word`
Fetches definitions from Urban Dictionary

#### Command: `wn  wordnik`
Wordnik operations

##### Options
    --limit limit

    Maximum number of results to return

    Default Value
    :   5

---

    --[no-]canon
    Use canonical

    If true will try to return the correct word root ('cats' -> 'cat'). If false returns exactly what was requested.

##### Subcommands
###### Command: `def  define`
Fetch definitions from Wordnik

Options

    --defdict defdict

    CSV list. Source dictionaries to return definitions from. If 'all' is received, results are returned from all sources. If multiple values are received (e.g. 'century,wiktionary'), results are returned from the first specified dictionary that has definitions. If left blank, results are returned from the first dictionary that has definitions. By default, dictionaries are searched in this order: ahd, wiktionary, webster, century, wordnet

    Default Value
    :   all

---

    -p|--part part

    Comma-separated list of parts of speech. See http://developer.wordnik.com/docs.html#!/word/getDefinitions_get_2 for list of parts.

    Default Value
    :   None


###### Command: `ex  example`
Fetch examples from Wordnik

Options

    -s|--skip skip

    Results to skip

    Default Value
    :   0

---

    --[no-]incdups
    Show duplicate examples from different sources


###### Command: `hyph  hyphen`
Fetches hyphenation and syllable stresses from Wordnik. Primary stress is red,
secondary stress is bright white.

Options

    --source source

    Get from a single dictionary. Valid options: ahd, century, wiktionary, webster, and wordnet.

    Default Value
    :   None


###### Command: `ori  origin`
Fetches etymologies from Wordnik

###### Command: `phr  phrase`
Fetches bi-gram phrases from Wordnik

Options

    --wlmi wlmi

    Minimum WLMI(weighted mutual info) for the phrase.

    Default Value
    :   13


###### Command: `pro  pronounce`
Fetches pronunciations from Wordnik

Options

    --pt ptype

    Text pronunciation type

    Default Value
    :   None

    ahd, arpabet, gcide-diacritical, IPA

---

    --src source

    Get from a single dictionary. Valid options: ahd, century, cmu, macmillan, wiktionary, webster, or wordnet

    Default Value
    :   None


###### Command: `rel  relate`
Fetches related words from Wordnik

Options

    --rell rell

    Restrict to the supplied relationship types

    Default Value
    :   10

---

    --relt reltypes

    Limits the total results per type of relationship type

    Default Value
    :   None

