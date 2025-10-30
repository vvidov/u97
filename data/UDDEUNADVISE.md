[📋 Table of Contents](../toc.md)

---

# uDdeUnadvise

Cancels an automatic link.

in:  |  $53  |  Link name   
---|---|---  

    $53="testlink"
    perform "uDdeUnadvise"
    if ($status=0)
    message "Link canceled"
    else
    message "Cancellation of link failed"
    endif