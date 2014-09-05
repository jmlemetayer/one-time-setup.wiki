# Basic Definitions
    UPALPHA        = <any US-ASCII uppercase letter "A".."Z">
    LOALPHA        = <any US-ASCII lowercase letter "a".."z">
    ALPHA          = UPALPHA | LOALPHA
    DIGIT          = <any US-ASCII digit "0".."9">
    SP             = <US-ASCII SP, space (32)>
    LF             = <US-ASCII LF, linefeed (10)>
    PUNCTUATION    = "." | "," | ":" | ";" | "?" | "!" | "-" | "+" | "=" | "_" | "<" | ">" | "@"

# General Syntax
    ParameterFile  = ParameterLines
    ParameterLines = ParameterLine LF [ ParameterLines ]
    ParameterLine  = ( BoolLine | StringLine | ListLine )
    ParameterName  = UPALHA | "_"
    ParemeterType  = "all" | "server" | "desktop"
    ParameterDesc  = ALPHA | DIGIT | SP | PUNCTUATION

## Bool Syntax
    BoolLine       = ParameterName ":" ParemeterType ":bool:" BoolDefault ":" ParameterDesc
    BoolDefault    = "y" | "n"

## String Syntax
    StringLine     = ParameterName ":" ParemeterType ":string:" StringDefault ":" ParameterDesc
    StringDefault  = ALPHA | DIGIT | SP | PUNCTUATION

## List Syntax
    ListLine       = ParameterName ":" ParemeterType ":list:" ListDefault ":" ListValues ":" ParameterDesc
    ListValues     = ListValue [ "," ListValues ]
    ListValue      = ALPHA | DIGIT | "_" | "-"
    ListDefault    = ListValue