[📋 Table of Contents](../toc.md)

---

# $concat

Concatenate up to 5 strings. 

$concat(Source, String{, String2{, String3{, String4}}})

## Parameters

Source, Stringstrings to be concatenated. 

## Return Values

Concatenated string. 

## Use

Allowed in all Uniface component types. 

    $1="Uniface "
    $2="is "
    $3="great"
    $4=$concat($1, $2, $3)
    ; $4 now contains "Uniface is great"